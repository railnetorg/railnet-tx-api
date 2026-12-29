# Review instructions

This service builds the unsigned transactions users sign against Railnet Conduits. Integrators
verify every response with railnet-tx-spec, or compare the two independent deployments. A change
that makes a response differ from the request, or lets a verifier accept one that does, moves funds.

@SECURITY-REVIEW.md

## Risk tiers

The tier comes from the files a PR touches, never from its size or author. One high path makes the PR high.

High: review deeply, and a human reads the diff before merging.
- The handler and its guards: `index.ts`, `guards.ts`
- What integrators verify against: `scripts/verify.ts`, `scripts/verify-viem.ts`, `docs/openapi.yaml`
- Dependencies: `package.json`, `bun.lock`
- CI: `.github/workflows/`

Low: everything else.

## Re-reviews

- Report a bug class once, with every location, so it is fixed in one commit.
- Mark a finding on code this PR did not change as Pre-existing.
- On a re-review, report only on lines changed since the last review, unless the finding is Important.
- Do not repeat a finding the author already fixed or answered in a thread.

## Cap the nits

Report at most five Nits per review.

## Do not report

- Formatting and lint.
- `bun.lock` churn. Still report a new package, a resolution source that is not the npm registry
  (git, tarball, other URL), or an integrity change without a version change.
