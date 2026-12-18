# ssrf-guard: SSRF protection for URL-fetching services (demo)

A small guard for services that fetch user-supplied URLs (site auditors, link previews, webhooks). It resolves DNS **before** any browser or HTTP request and rejects anything that is not a public `http(s)` target with a `400`.

> This repository describes the behaviour and shows the test run. The source code is in a private repository and can be shared on request.

## What it blocks
- Loopback, RFC 1918, link-local **including cloud metadata `169.254.169.254`**, CGNAT, documentation, reserved and multicast ranges.
- IPv6 loopback, ULA and link-local; **IPv4-mapped IPv6** (`::ffff:127.0.0.1`).
- **DNS rebinding:** a host where *any one* of several A/AAAA records is private.
- Credentials in the URL, non-standard ports (for example Redis 6379), non-http schemes, unresolvable hosts.

## Usage pattern
```js
const { url, addresses } = await assertPublicUrl(input); // throws SsrfError (status 400)
// pin the connection to `addresses` and re-check every redirect hop
```

## Test run
```
✔ 400 for credentials (0.088542ms)
✔ 400 for redis port (0.220958ms)
✔ 400 for dns failure (0.071334ms)
✔ 400 for invalid (0.06675ms)
ℹ tests 13
ℹ suites 0
ℹ pass 13
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 49.112666
```

**Stack:** Node.js 20+ (`node:dns`, `node:net` BlockList), zero dependencies.
