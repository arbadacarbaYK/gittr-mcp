# gittr-mcp Signing Guide

This document explains what requires signing in gittr-mcp and what doesn't.

**MCP is not the gittr website.** gittr-mcp signs with a local **nsec / hex privkey** (NIP-98 to the bridge, NIP-34 to relays). It does **not** use NIP-07, Amber, or NIP-46. Console lines like `RemoteSigner` / `No OPEN bunker sockets` are from **gittr.space in the browser**, not from this package. Website Push uses NIP-07 or a remote signer; this guide is the agent path only.

A repo announcement uses the same clone addresses as the website Push, with `git.gittr.space` first. GitHub stays in `source`. `mirrorRepo` copies the forge repo onto gittr’s server first so those addresses have something to serve. The announcement is also sent to `wss://relay.gittr.space`. A socket that never opens does not count as accepted.

---

## Authentication Required for Bridge Pushes (UPDATED 2026-02-13)

**The bridge API now requires Nostr authentication.** This prevents:
- Unauthenticated spam/DOS on your server
- Unauthorized file pushes
- Abuse of the temporary storage layer

### What Changed

| Before | After |
|--------|-------|
| `pushToBridge()` required only `ownerPubkey` | Now requires `privkey` for authentication |
| No server-side verification | Bridge verifies Nostr signature before accepting files |
| Anyone could push to any repo | Only authenticated users can push to their own repos |

---

## What Does NOT Require Signing

### Read Operations
- `listRepos()` — queries Nostr relays, no auth needed
- `searchRepos()` — full-text search, no auth
- `getRepo()` — fetch repo metadata, no auth
- `listIssues()` / `listPRs()` — read-only relay queries
- `getFile()` — read file content, no auth
- `listStars()`, `getTrendingRepos()`, `exploreRepos()` — discovery features

---

## What Requires Signing

### Write Operations (Nostr Events)

All these publish signed Nostr events to relays:

| Function | Kind | Requires |
|----------|------|----------|
| `publishRepoAnnouncement()` | 30617 | `privkey` |
| `publishRepoState()` | 30618 | `privkey` |
| `createIssue()` | 1621 | `privkey` |
| `createPR()` | 1618 | `privkey` |
| `createRepo()` | 30617 + bridge push | `privkey` (for both) |
| `forkRepo()` | 30617 | `privkey` |
| `addCollaborator()` | (meta event) | `privkey` |
| `starRepo()` / `unstarRepo()` | kind **7** (NIP-25 on kind **30617** event id) | `privkey` |
| `watchRepo()` | (meta event) | `privkey` |
| `createRelease()` | (meta event) | `privkey` |
| `submitBounty()` | (meta event) | `privkey` |

---

## Bridge Authentication (Technical Details)

### How It Works

1. **Agent requests a challenge** from `/api/nostr/repo/push-challenge`
2. **Agent signs the challenge** with their Nostr private key
3. **Agent includes signed challenge** in `Authorization: Nostr <base64>` header
4. **Bridge verifies signature** before accepting the push
5. **Push succeeds** only if signature is valid and matches the claimed pubkey

### Auth Headers

Two methods supported:

```bash
# NIP-98 style (recommended)
Authorization: Nostr eyJwdWJrZXkiOiAiLi4uIiwgInNpZyI6ICJuZXcifQ==

# Or direct headers
X-Nostr-Pubkey: <hex-pubkey>
X-Nostr-Signature: <hex-signature>
```

### gittr-mcp Usage

```javascript
const gittr = require('gittr-mcp');

// Authenticated push (REQUIRED now)
const result = await gittr.pushToBridge({
  ownerPubkey: '64-char-hex-pubkey',
  repo: 'my-repo',
  branch: 'main',
  files: [{ path: 'README.md', content: '# Hello' }],
  privkey: '64-char-hex-privkey'  // ← Required!
});

// Delete a file or whole folder on the tip (parity with gittr UI)
await gittr.pushToBridge({
  ownerPubkey: '64-char-hex-pubkey',
  repo: 'my-repo',
  branch: 'main',
  files: [],
  deletedPaths: ['docs/old-folder', 'tmp/scratch.txt'],
  commitMessage: 'chore: remove obsolete paths',
  privkey: '64-char-hex-privkey',
});
```

Or use `createRepo()` which handles auth automatically:

```javascript
const result = await gittr.createRepo({
  name: 'my-repo',
  description: 'My awesome repo',
  files: [{ path: 'README.md', content: '# Hello' }],
  privkey: '64-char-hex-privkey'  // Auto-loads if .nostr-keys.json exists
});
```

---

## MCP identity binding (mandatory, relay-backed)

There is **no environment flag** to skip this. The MCP will not let a caller use one identity’s `privkey` while targeting another user’s repository unless that pubkey is **explicitly authorized on the owner’s latest kind 30617** as read from relays.

| Action | Who may sign |
|--------|----------------|
| **`pushToBridge`** | Repository **owner**, or any hex pubkey listed on the latest 30617 **`maintainers`** tags (plus the event author). |
| **`mergePullRequest`**, **`markPullRequestMerged`** (kind **1631**) | Repository **owner**, or — if the latest 30617 includes any **`merge_maintainers`** tag — **only** owner + pubkeys on those tags. If **`merge_maintainers` is absent**, merge follows the same set as push (owner + `maintainers`). |
| **Other `publishStatusForRoot` kinds** (1630 reopen, 1632 close, 1633 draft) | Same rule as **push** (owner + `maintainers`). |

Non-owners **must** pass **`repoId`** so the MCP can query `30617` with `#d` and `authors=[owner]`. If relays return no announcement, non-owner actions are **denied** (fail closed).

Contributors who are **not** on `maintainers` / `merge_maintainers` can still open **PRs** (`createPR` signs as themselves; no repo-owner impersonation).

---

## Security Benefits

1. **No unauthenticated bridge pushes** — challenge + `Authorization: Nostr …` is always required when pushing.
2. **No cross-repo identity confusion in the MCP** — owner actions require the owner’s key unless explicitly relaxed.
3. **Rate limiting** — per-pubkey limits prevent abuse (bridge-side).
4. **Audit trail** — pushes and signed events are attributable to a pubkey.

---

## SSH Keys (gittr bridge — live)

SSH keys for **git clone/push** to `git.gittr.space` are **Nostr kind 52** events. The bridge writes `authorized_keys` for matching pubkeys (owners and permission targets).

- **UI:** Settings → SSH Keys → paste `~/.ssh/id_ed25519.pub` (browser keygen is not OpenSSH-format).
- **CLI:** `gn ssh-key add ~/.ssh/id_ed25519.pub`
- **Not** the same as GitHub OAuth on that page (import/API only).
- **MCP** uses HTTPS + Nostr auth headers, not SSH. Prefer `https://git.gittr.space/<hex>/<repo>.git`. The November 2026 OpenSSH password bypass and the post-quantum key-exchange notes do not change this path. New human SSH keys should still be Ed25519.

---

## Credentials File

gittr-mcp auto-loads credentials from:

1. `.nostr-keys.json` (workspace)
2. `~/.nostr-identity.json`
3. `~/.config/gittr/keys.json`

Format:
```json
{
  "nsec": "nsec1...",  // or hex private key
  "npub": "npub1...",
  "pubkey": "64-char-hex"
}
```
