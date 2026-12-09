# azure-ai repository hardening

Reviewed `main` at `2ae8328a0ac2d238021036f4b68e0fc76aeaf3d6`. Verified code commit is `ee73834d9e6acd1fe0a974ae42b3c62c572fbed5`. This Kujo package provides Azure deployment chat. Tests use Kujo 1.10.0 and deterministic injected transport. Where the provider release script runs driver tests, they resolve imports from the AI SDK source at `f3126dded28102f40d0ddecd50a559105c66f905`.

| ID | Priority | Area | Finding and evidence | Status |
| --- | --- | --- | --- | --- |
| HTTP-01 | P2 | Native transport and failure semantics | `src/azure_ai.kujo` did not reject every invalid HTTP status before treating the value as a provider response. Injected fixtures failed the new assertion on the audit base. The native boundary now rejects values outside the integer range 100–599 through its existing error shapes. | Fixed |

The release script covers native request construction and response decoding. The source review for this finding traced public exports, the injected and default transport boundaries, and valid HTTP error handling. This package does not own agent context, persistence, queues, or concurrency. The change adds no I/O, dependencies, or public options. Legitimate HTTP statuses, wire payloads, request authentication, exports, and formats are preserved. Performance was not benchmarked for this error-path correction. No downstream change or live service verification was required.

| Command | Before | After |
| --- | --- | --- |
| `KUJO_MODULE_PATH=<AI SDK checkout> bash scripts/release_quality_gate.sh` | 7 tests passed | 8 tests passed |
| `kujo test-run -v tests/native_tests.kujo` with regression added | New assertion failed | Passed as part of release gate |
| `git diff --check` | Clean checkout | Passed |

## Transport result follow-up

Reviewed `main` at `95ee6bf15ccb51ecd19925989becb80393352de4` and verified `edc0a1f8ccd4e34a7f01d8717666637b582148ef`. An injected transport that returned a plain dictionary fell through the existing Result match and returned no usable response. A type check at the transport boundary now returns the standard `ok: false` response with a diagnostic. Existing transport, HTTP status and data behavior passed the same test gate.

The follow-up reviewed the public exports, deployment URL, Entra and API-key routing, payload decoding, and credential-safe error diagnostics, fixtures, examples, and package manifest. The package has no third-party dependencies, background work, persistent state, MCP schema, or local prompt assembly. The runtime owns buffering and the network timeout. No performance improvement is claimed.

On Kujo 1.10.0, the 8 baseline tests passed, and the new non-Result regression failed with an invalid index operation. The offline gate passed 9 tests after the change. The source consumer smoke and `git diff --check` also passed. Live provider and published tag verification are outside this follow-up.
