# jvmao — Clash Proxy Configuration

## Setup

1. Copy the example config:
   ```bash
   cp config.example.yaml config.yaml
   ```
2. Edit `config.yaml` and fill in your proxy server addresses and passwords.
3. Set a strong random string for the `secret` field under `external-controller`.

## Security Notes

- **`config.yaml` is gitignored** — never commit files containing real proxy credentials.
- Keep `allow-lan: false` unless you specifically need LAN access, and if so, restrict `bind-address` to your LAN subnet.
- Always set a `secret` on `external-controller` to prevent unauthorized API access.

> **⚠ IMPORTANT:** Previous versions of this repo contained hardcoded proxy passwords
> in the git history. If you have been using any of those credentials, **rotate them
> immediately** — the passwords are still visible to anyone who clones the repo and
> inspects the history. Consider purging the history with
> [`git filter-repo`](https://github.com/newren/git-filter-repo) or recreating the
> repository from scratch.
