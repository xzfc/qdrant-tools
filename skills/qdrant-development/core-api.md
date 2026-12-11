# API changes

Qdrant exposes user-facing APIs via REST and gRPC (mostly interchangeable).

To update gRPC API, update the `.proto` files in `lib/api/src/grpc/proto`, then regenerate Rust `lib/api/src/grpc/qdrant.rs` by building the `api` package (`cargo check -p api`, or any package that depends on it).

To update REST API (CI checks that all of these agree):
1. Modify the relevant Rust endpoint/struct (might be in any of the packages, usually `segment` or `collection`).
2. Update specs in `openapi/*ytt.yaml`.
3. Add new schema definitions to `src/schema_generator.rs`.
4. Run `tools/generate_openapi_models.sh`.
   Do this at very end; after all code changes are done and all compiler errors are fixed.
5. Update integration tests in `tests/openapi`.

A new endpoint must also be added in the same PR to:
- `EXPECTED_NUMBER_OF_APIS` in `tests/openapi_consistency_check.sh`.
- `ACTION_ACCESS` table in `tests/consensus_tests/auth_tests/test_jwt_access.py`.
- `REST_ENDPOINT_WHITELIST` / `GRPC_ENDPOINT_WHITELIST` in `src/common/metrics/requests.rs`.
  Keep them sorted, they are binary-searched.

If Qdrant Edge exposes the feature you're changing, update Edge too, see [./edge-lib.md].
