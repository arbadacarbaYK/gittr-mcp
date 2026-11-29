# Security advisory triage (gittr-mcp)

Inbound CVE / GHSA intel mapped onto this package should be checked for **reachability**, not only “dependency name appears in the lockfile.”

## Transport model

`server.js` exposes MCP **only** over `StdioServerTransport`:

- one `Server` instance
- one `connect(transport)` at process start
- **no** `StreamableHTTPServerTransport` / HTTP MCP surface
- **no** MCP resource templates (`UriTemplate` / exploded `{/id*}` patterns)

Hosts (Cursor, Claude Desktop, etc.) spawn one stdio child per session.

## CVE-2026-25536 / GHSA-345p-7cg4-v4c7

**Package:** `@modelcontextprotocol/sdk` (cross-client data leak via shared server/transport reuse; mainly Streamable HTTP / multi-transport).  
**Patched:** `>= 1.26.0`  
**gittr-mcp:** depends on `@modelcontextprotocol/sdk@^1.32.1`.

**Reachability:** **Not reachable.** We never reuse one transport across HTTP clients and never `connect()` the same protocol to multiple transports. Stdio one-shot process model does not hit the advisory’s deployment pattern.

**Verdict:** false positive for fleet deep-triage of [[gittr-mcp]] at current tip.

## CVE-2026-0621 / GHSA-8r9q-7v3j-jr4g (also GHSA-cqwc-fm46-7fff)

**Package:** `@modelcontextprotocol/sdk` (`UriTemplate` ReDoS on exploded resource templates).  
**Patched:** `>= 1.25.2`  
**gittr-mcp:** SDK above floor; tools-only server (no resource template registration).

**Reachability:** **Not reachable.** No `resources/read` templates with exploded array patterns.

**Verdict:** false positive for [[gittr-mcp]].

## CVE-2026-104850 / GHSA-6qxp-vccf-f47h

**Package:** `@modelcontextprotocol/sdk` (OAuth client sends credentials to an authorization server chosen by the MCP server).  
**Affected:** `1.12.0`–`1.30.1`  
**Patched:** `>= 1.31.0` (this repo depends on `^1.32.1`)

**Reachability:** **Not reachable.** gittr-mcp is an MCP **server** on stdio. It does not construct an OAuth client, `authProvider`, or HTTP/SSE client transport. The advisory applies to apps that connect *out* to another MCP server with stored OAuth credentials. Test helpers that spawn `server.js` over stdio do not send OAuth secrets.

**Verdict:** lockfile used to match because `1.30.0` was inside the affected range. Upgraded so the Dependencies tab stops listing it. Still not an exploitable path in this package.

## SDK lockfile pins (fast-uri / hono / qs and the November 2026 batch)

OSV.dev matches **transitive** copies that ship with `@modelcontextprotocol/sdk`, plus `node-forge` from the dev packager `@anthropic-ai/mcpb` and `minimatch` from dev `nodemon`. gittr-mcp does not import these packages itself. Upstream has not bumped them yet, so `package.json` `overrides` force patched versions:

| Package | Was locked | Override | Why it showed up |
| --- | --- | --- | --- |
| `fast-uri` | 3.1.8 | **3.1.9** | AJV on the **stdio** `Server` path — loaded at startup. Stay on 3.x (`ajv` asks for `^3`). 3.1.8 still matches scheme spoofing, host confusion, scheme injection, and path equivalence (CVE-2026-110306 / 110180 / 110725 / 110095) |
| `hono` | 4.13.7 | **4.13.23** | SDK HTTP helpers — **not** used (stdio only). 4.13.7 matches csrf ping, form validator, mount path, serveStatic double-decode, RegExpRouter, and css helper (CVE-2026-126355 / 126356 / 126357 / 109955 / 126358 / 126359) |
| `@hono/node-server` | 2.1.0 | **2.1.11** | Same unused HTTP stack. 2.1.0 matches backslash path split, WebSocket `ECONNRESET` crash, and serveStatic double-decode (CVE-2026-126210 / 126343 / 118663) |
| `body-parser` | 2.3.0 | **2.4.0** | Express under the SDK. Trailing bytes after a compressed body (CVE-2026-111181). **Not** used on stdio |
| `qs` | 6.16.0 | **6.17.1** | Express / body-parser. `stringify` comma arrays (CVE-2026-110816). **Not** used on stdio |
| `ip-address` | 10.7.3 | **10.7.7** | `express-rate-limit`. Zone-id quadratic match (CVE-2026-111997). **Not** used on stdio |
| `node-forge` | 1.4.0 | **1.4.4** | `@anthropic-ai/mcpb` only, when a maintainer packs a `.mcpb`. 1.4.0 matches the Forge X.509, PKCS, PEM, TLS, and ASN.1 batch. 1.4.3 is the first clean release; 1.4.4 is current |
| `minimatch` | 10.2.6 | **11.0.9** | `nodemon` (dev). Glob-parts DoS is fixed only from **11.0.1** (CVE-2026-118764); the 10.x line has no fix. nodemon calls `minimatch()` and 11 still ships that CommonJS export |
| `proxy-addr` | 2.0.7 | **2.0.8** | Express `req.ip` helper — **not** used on stdio. 2.0.7 is CVE-2026-90711 (critical IP spoof) |
| `brace-expansion` | 5.0.9 | **5.0.12** | `minimatch` (dev). Same brace DoS family as the gittr UI pins |

**Earlier CVEs still covered by these floors:** fast-uri CVE-2026-75931 / 75975 / 75899 / 76172 / 86472; hono CVE-2026-84363 / 84364 / 84365; qs CVE-2026-82417 / 82562; proxy-addr CVE-2026-90711; brace-expansion CVE-2026-102276 / 102277 / 102278; ip-address link-local / special-range checks through 10.7.0.

A lockfile match is still not proof gittr-mcp is exploitable (especially hono / express / forge paths the stdio server never calls). Pinning stops the Dependencies tab from flagging known-patched versions inside the `.mcpb`.

## CVE-2023-54404 / GHSA-mrhx-c7xc-m3w5

**Package:** `zod` (unbounded issue lists while validating a huge array, set, or map).  
**Affected:** every release before **4.6.6**. Zod 3, including 3.25.76, stays affected. There will not be another Zod 3 release.  
**gittr-mcp:** direct dependency and `overrides.zod` are both **4.6.7** (npm rejects an override specifier that differs from the direct pin). That replaces the nested `zod@3.25.76` from `@anthropic-ai/mcpb`. The Dependencies tab treats every `zod` pin as direct because `package.json` lists the name.

**Reachability:** **Not reachable on the server.** `server.js` does not import Zod. Nothing in this process validates a visitor-supplied array. `mcpb` uses Zod only when a maintainer packs a local manifest.

**Verdict:** lockfile used to match on `zod@3.25.76` (and the direct `4.4.3` pin is also below 4.6.6). Override so the next Dependencies scan has nothing inside the range.

## Regression guard

`tests/mcp-sdk-reachability.test.js` fails the suite if:

- resolved SDK is below `1.31.0` (CVE-2026-104850 floor; also covers CVE-2026-25536), or
- `server.js` starts importing Streamable HTTP / SSE MCP transports, or
- resource-template APIs are wired in without an explicit triage update here, or
- lockfile `body-parser` / `fast-uri` / `hono` / `@hono/node-server` / `qs` / `proxy-addr` / `brace-expansion` / `ip-address` / `minimatch` / `node-forge` fall below the override floors.
