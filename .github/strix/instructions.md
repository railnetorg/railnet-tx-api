White-box security review of ONE pull request to railnet-tx-api, Railnet's transaction API: a
stateless Bun HTTP service that builds the unsigned `approve`, `deposit` and `redeem` transactions
a user signs against a Railnet Conduit. It holds no keys and makes no chain reads. Integrators
verify every response with railnet-tx-spec, or query the two independent deployments (Cloudflare
Worker, Google Cloud Run) and reject any difference. A forged transaction should therefore need two
unrelated compromises, or be caught by the verifier.

You are reviewing the CHANGES in this pull request (diff scope). Read the surrounding code as needed,
but report only issues the change introduces or makes reachable. Say so if a finding pre-dates the PR.

## Hard scope rules
- Scope is this source tree and what you run inside the sandbox. Nothing else.
- Send NO traffic to real external hosts: no railnet.sh, railnet.dev, railnet.org, workers.dev,
  run.app, and no blockchain RPC endpoint. For chain checks use a local Anvil node only. Use dummy keys.
- This is a quick review: stop when the concerns below have been checked against the diff.

## Concerns, in priority order
1. **Calldata integrity.** Can the returned `to`, `data`, `value` (or any other field) differ from
   what the request asked for? Consider value encoding (hex/decimal, leading zeros, negative, larger
   than uint256), address casing and checksums, `data` case and length, prototype keys, duplicate
   JSON keys, non-string types, and a request for a different chain, Conduit or receiver.
2. **Insecure defaults.** A missing or null field must be rejected, not defaulted: above all
   `minOutput` (a zero slippage floor) and `salt` (a server-chosen value cannot be rebuilt or
   compared by the client). Any new optional field needs the same scrutiny.
3. **Verifier and spec drift.** Do `docs/openapi.yaml`, `scripts/verify.ts`, `scripts/verify-viem.ts`
   and the handler still agree after this change? A response field the verifiers do not compare is
   a field one compromised deployment can change.
4. **Request handling.** Body limits (chunked, no Content-Length), content type, method and path
   normalisation, CORS, auth ordering (nothing expensive or logged before the API key check), error
   leakage, and inputs that are expensive to process.
5. **Supply chain.** New or changed dependencies in `bun.lock`, a resolution that is not the npm
   registry, and anything that makes the handler and the verifier share more code (one malicious
   release would corrupt both the builder and the check).

## Reporting
Report concrete, reproduced findings with a PoC. Mark anything reasoned from code rather than
reproduced. A change that lets the service return, or a verifier accept, a transaction different
from what the user asked for is HIGH. If the diff touches none of the concerns, say so briefly.
