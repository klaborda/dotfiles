---
name: Homelab Vault
description: Use when reading, writing, listing, or managing secrets in the homelab OpenBao vault with the bao CLI (bao.laborda.me, kv/homelab/*) — logging in, fetching a secret to use in a command, or finding the right path.
---

# Homelab Vault (OpenBao)

Secrets server: `https://bao.laborda.me` (OpenBao on `server`, KV v2 mount
`kv/`, base path `kv/homelab/`). CLI is `bao` (OpenBao's Vault-compatible CLI).
Full server docs live in `server/openbao-compose/README.md` in the homelab repo.

## The one hard rule

**Never print secret values.** Do not echo, cat, log, or otherwise output a
secret's value to the terminal or into conversation. Secrets exist to be piped
into other commands, never displayed. Path names and key names are fine to
show; values are not.

## Login

```bash
bao login -method=oidc
```

Opens a browser (Pocket ID) and a localhost callback. Human access is gated by
the `homelab-users` group. Verify with:

```bash
bao token lookup
```

If OIDC is unavailable, the admin userpass account is the fallback
(`bao login -method=userpass username=admin`) — use it only when OIDC is down.

## Finding paths

Path names are not secret — listing is safe to display:

```bash
bao kv list kv/homelab
```

Known paths:

- `kv/homelab/media-stack` — media stack credentials
- `kv/homelab/adguard-sync` — AdGuard Home sync sidecar (keys: `username`, `password`)

## Reading a secret safely

The base form (never run bare — it dumps the values to stdout):

```bash
bao kv get -format=json kv/homelab/media-stack
```

JSON shape is KV v2: values under `.data.data`, metadata under `.data.metadata`.

Pipe it; don't print it:

```bash
# Extract one field and use it in another command
TOKEN=$(bao kv get -format=json kv/homelab/media-stack | jq -r '.data.data.api_key')
curl -sS -H "Authorization: Bearer $TOKEN" https://example.internal/api

# Single-field shortcut (plain text, still never echo it)
export DB_PASS="$(bao kv get -field=password kv/homelab/media-stack)"
```

If a pipeline would print the value, redirect it to a `chmod 600` file under
`/run` or `/tmp` instead, or capture it in a shell variable — never let it hit
the visible output.

## Writing a secret

```bash
# Value via stdin so it stays out of shell history
read -rs VALUE && printf '%s' "$VALUE" | bao kv put kv/homelab/<path> key=-
```

`key=@file` also works to read a value from a file. KV v2 keeps versions; use
`bao kv rollback`, `bao kv get -version=N`, and `bao kv metadata remove` for
history and deletion.
