# Security policy

## Reporting a vulnerability

Do not open a public issue for a security problem.

Write to hello@faxforagents.com with what you found, how to reproduce it and what an attacker could
do with it. We answer within 72 hours and keep you informed until it is fixed.

## Scope

In scope: this repository, the client libraries and tools published by the `faxforagents`
organization, and the `api.faxforagents.com` and `mcp.faxforagents.com` services.

Out of scope: findings that need a compromised machine or a leaked API key you already hold. Also out
of scope: rate limit exhaustion of your own key, and scanner output without a demonstrated impact.

## Handling your API key

Keys look like `ffa_live_...` and `ffa_test_...`. A live API key spends your prepaid wallet.

- Keep keys in environment variables, never in source control.
- The official clients read `FAXFORAGENTS_API_KEY` and send it to `api.faxforagents.com` only.
- Rotate an exposed key at once with `POST /v1/api-keys/{key_id}/rotate`. The old API key keeps working
  for 24 hours so a deploy can catch up, then stops.
- Give an agent a key of its own with the scopes it needs and nothing more. An agent's API key can never
  carry `approval:decide`, `key:admin`, `policy:admin`, `agent:admin`, `billing:write` or
  `webhook:admin`.

## Dependency advisories (checked 23 Dec 2026)

- uuid and got are forced with `overrides`: uuid 11.1.1 fixes GHSA-w5hq-g745-h8pq and got 11.8.6 fixes
  GHSA-pfrx-2q88-qq97. `@botpress/cli` 7.1.17, the latest, asks for uuid 9 and got 9. The build, the type
  check, `bp lint`, the tests and the example build all pass on them.
- got is used only by the CLI's update check, through latest-version and package-json 6.5.0. got 11 refuses
  the options package-json passes ("The `GET` method cannot be used with a body"). The CLI catches that and
  logs it at debug level, so `bp` no longer prints "Update available". Dependabot bumps the pinned CLI every
  week, so nothing is missed. Remove both overrides once the CLI asks for these versions.
- zod 3.25.76 stays (GHSA-mrhx-c7xc-m3w5, fixed in zod 4.6.6). It comes through `@botpress/chat` and
  `@bpinternal/tunnel` under the CLI, which is development tooling. The integration's runtime dependencies
  are `@botpress/sdk` and `faxforagents`, and the runtime install holds no zod. Both packages ask for zod 3.
