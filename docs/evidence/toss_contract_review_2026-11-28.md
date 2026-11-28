# Toss REST contract baseline refresh — 2026-11-28 KST

The [official REST document](https://openapi.tossinvest.com/openapi-docs/latest/openapi.json)
reports version 1.2.31. Its raw SHA-256
`3509799db0ab7e85e811728dc98f5e64265891ca3c5631c40f306482d78c4b0c`
matches the failed [scheduled CI job](https://github.com/team-muel/toss-trading-core/actions/runs/46088856360/job/140804760031).
That job passed 1,974 Python 3.11 tests and governance before the OpenAPI
verifier rejected the version/hash mismatch and two unclassified GETs.

The [new hash index](toss_openapi_1_2_31_observed_2026-11-28.json) compares
canonical operation and schema hashes to the [1.2.24 index](toss_openapi_1_2_24_observed_2026-10-10.json):
43 operations and 109 schemas, with no removals. All previously required
operation objects retain their hashes. The three changed operation objects
are disabled modification/cancellation operations; the only changed existing
schema is `OrderCreateRequest`, referenced directly by the disabled create-order
operation. All local references in the new document resolve.
The historical index is not the full historical document: this comparison does
not establish equality of every other shared OpenAPI component or behavior.

- `GET /api/v1/rankings/investor-trading` is a separate OAuth market-data
  endpoint. Its count is 1–100 and each investor group's ranking time can differ
  or be unavailable. It is not a substitute for the existing ranking endpoint.
- `GET /api/v1/transactions` is OAuth- and account-scoped via
  `X-Tossinvest-Account`, with date filtering and cursor pagination. The documented
  responses distinguish settled, unsettled and cancellation activity. This is
  not validation of completeness or authority to feed account truth or the ledger.
- Both GETs are documented but disabled. Existing required endpoints, order
  capabilities, live-trading flags, verifier, and CI triggers remain unchanged.
  No broker credentials, actual account request, or order was used.

A new version, raw digest, or unclassified operation will still fail closed.
The baseline on the feature branch is not merged acceptance or independent
review. Use the normal pull-request and merge-queue process.
