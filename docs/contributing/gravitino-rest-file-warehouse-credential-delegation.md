# Gravitino REST catalog with a file warehouse: credential delegation failure

Date: 2026-08-24

Status: fixed locally and verified against a live Gravitino deployment; not yet committed or submitted upstream.

## Scope

This note records a failure found while testing Daft's Gravitino Iceberg REST read/write support against Apache Gravitino 0.7.0. It documents the symptom, the distinction from the earlier no-op authentication fix, the root cause, the local Daft change, and the exact verification path.

The Daft source used for the test was:

- Repository: `/Users/kyotom/Program/vscode/Daft`
- Branch: `demo/gravitino-cdc-write`
- Starting HEAD: `378a2751bdc9b5ff70aef08fb6afcad01e2cfee4`
- Daft version: `0.3.0-dev0`
- PyIceberg version: `0.11.1`
- Gravitino version: `0.7.0-incubating`

Relevant existing commits:

- `378a2751b feat(catalog): support writing Gravitino Iceberg tables on REST catalogs`
- `3fe3a5e62 fix(catalog): declare noop auth for Gravitino Iceberg REST catalogs`

## Symptom

Loading an Iceberg table through a Gravitino REST catalog backed by a `file://` warehouse failed before Daft could read or write the table:

```text
pyiceberg.exceptions.ServerError: NotSupportedException:
Doesn't support credential vending, please add credential-provider-type
to the catalog configurations
```

The failing request reached the standalone Gravitino Iceberg REST service successfully:

```text
GET /iceberg/v1/namespaces/demo/tables/input
```

This confirmed that catalog discovery, hostname routing, and REST endpoint selection were already working.

## Why the existing no-op authentication fix did not cover it

Commit `3fe3a5e62` fixes HTTP authentication. Without an explicit credential, PyIceberg 0.11.1 could install its legacy OAuth manager and emit:

```text
Authorization: Bearer None
```

Daft now passes `auth={"type": "noop"}` when no `credential`, `token`, or `auth` property is configured. That prevents the invalid Authorization header and fixes the corresponding 401 response.

The new failure is a separate Iceberg REST protocol feature. PyIceberg also emits:

```text
X-Iceberg-Access-Delegation: vended-credentials
```

This header asks the REST server to return temporary storage credentials. It is independent of OAuth/Bearer authentication, so selecting the no-op authentication manager does not remove it.

## Root cause

PyIceberg 0.11.1 configures the delegation header in `RestCatalog._config_headers` using:

```python
session.headers.setdefault(
    "X-Iceberg-Access-Delegation",
    "vended-credentials",
)
```

Therefore every REST catalog requests credential vending unless the header is otherwise present.

The test catalog used a local warehouse:

```text
file:///.../warehouse
```

A local filesystem does not need temporary object-store credentials. Gravitino 0.7 nevertheless has to process the explicit `vended-credentials` request and rejects it because no supported S3 credential provider is configured.

Setting the header to an invented value such as `none` is not a valid workaround. The live server rejected it with:

```text
IllegalArgumentException: X-Iceberg-Access-Delegation: none is illegal,
Iceberg REST spec supports: [vended-credentials,remote-signing],
Gravitino Iceberg REST server supports: vended-credentials
```

Configuring a fake S3 credential provider for a `file://` warehouse would also misrepresent the storage configuration and was not used.

## Local Daft change

The change is in `daft/catalog/__gravitino/_catalog.py`, in `_open_iceberg_table_via_rest`.

After PyIceberg creates the REST catalog, Daft removes PyIceberg's implicit delegation header only when all of the following are true:

1. The configured warehouse URI has the `file` scheme.
2. The caller did not explicitly configure `header.X-Iceberg-Access-Delegation`.

Conceptually:

```python
catalog = load_catalog(table_info.catalog, **props)

delegation_header = "X-Iceberg-Access-Delegation"
if (
    urlparse(props.get("warehouse", "")).scheme == "file"
    and f"header.{delegation_header}" not in props
):
    catalog._session.headers.pop(delegation_header, None)

return catalog.load_table(f"{table_info.schema}.{table_info.name}")
```

This deliberately preserves the default request for S3 and unknown/missing warehouse schemes, where credential vending may be required. It also preserves an explicit user choice.

## Unit-test coverage

Tests were added to `tests/catalog/test_gravitino.py` for these cases:

- A `file://` warehouse removes PyIceberg's implicit `vended-credentials` header.
- An `s3://` warehouse keeps the header.
- An absent/empty warehouse keeps the header because Daft cannot safely infer the storage scheme.

The complete Gravitino test module passed:

```shell
cd /Users/kyotom/Program/vscode/Daft
DAFT_RUNNER=native uv run pytest tests/catalog/test_gravitino.py -q
```

Result:

```text
74 passed in 0.56s
```

## Live reproduction and verification

The end-to-end harness is in `/Users/kyotom/Program/vscode/dag-gen/ci/gravitino-iceberg-e2e.sh`. It starts:

- Apache Gravitino 0.7.0 with its embedded/dynamic Iceberg REST catalog service.
- A standalone `apache/gravitino-iceberg-rest:0.7.0-incubating` REST backend.
- A Gravitino catalog registered with `catalog-backend=rest` and a `file://` warehouse.
- The dag-gen container for compilation and generated-code validation.

The host-side local Daft runtime is used for seeding, executing the generated pipeline, and verifying its output.

Build and install the modified Daft wheel:

```shell
cd /Users/kyotom/Program/vscode/Daft
uv build --wheel --out-dir /tmp/dag-gen-daft-wheel-fixed

cd /Users/kyotom/Program/vscode/dag-gen
uv pip install --python .venv/bin/python --force-reinstall --no-deps \
  /tmp/dag-gen-daft-wheel-fixed/daft-0.3.0.dev0-cp310-abi3-macosx_11_0_arm64.whl
```

Run the end-to-end test:

```shell
cd /Users/kyotom/Program/vscode/dag-gen
DAFT_LOCAL_PYTHON=.venv/bin/python ci/gravitino-iceberg-e2e.sh
```

Before the change, the seed step failed while loading `demo.input` with the credential-vending error above. After the change, the same environment completed the real Iceberg overwrite/read pipeline and printed:

```text
Gravitino REST-backed Iceberg read/write passed:
{'id': [1], 'amount': [20], 'status': ['PAID']}

Gravitino API registration, embedded Iceberg REST metadata,
and generated Python checks passed
```

## Compatibility and follow-up

The current implementation accesses PyIceberg's private `RestCatalog._session` attribute. It is narrowly scoped and verified on PyIceberg 0.11.1, but it is not an ideal long-term extension point and could change between PyIceberg releases.

Before submitting the Daft change upstream, consider:

1. Encapsulating the private-session manipulation in a small compatibility helper with a clear error or fallback for incompatible PyIceberg versions.
2. Adding a live integration test for Gravitino REST plus `file://` storage if the upstream CI environment can run Gravitino.
3. Opening a PyIceberg issue or patch to provide a public way to disable implicit credential delegation. Daft could then use that configuration instead of touching `_session`.
4. Retaining the existing no-op authentication tests because HTTP authentication and storage credential delegation are independent failure modes.
