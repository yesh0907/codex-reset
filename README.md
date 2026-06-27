# codex-reset

A tiny stdlib-only Python CLI that reports your **Codex rate-limit reset credits** and **usage windows** from the shell — a stateless, scriptable port of the reset-checking logic from [jordan-edai/codex-reset-watcher](https://github.com/jordan-edai/codex-reset-watcher) (a macOS Swift menu-bar app).

No pip installs. No dependencies beyond Python 3.8+ and a Codex login on disk.

## What it does

1. Reads your Codex login from `~/.codex/auth.json` (or `$CODEX_HOME/auth.json`).
2. Decodes the `id_token` JWT to resolve your `chatgpt_account_id` (falls back to the access token's claim, then `tokens.account_id`).
3. Calls the same backend endpoints the desktop app uses, with the same headers:
   - `GET https://chatgpt.com/backend-api/wham/rate-limit-reset-credits`
   - `GET https://chatgpt.com/backend-api/wham/usage`
4. Prints usage windows (5h / weekly) and the reset-credit ledger.

## Usage

```
codex-reset            # usage windows + reset credits (default)
codex-reset usage      # just the 5h / weekly rate-limit windows
codex-reset credits    # just the reset-credit ledger
codex-reset json       # raw merged JSON for scripting
codex-reset --help
```

### JSON mode (for scripting)

```
codex-reset json | jq '.reset_credits.available_count'
```

## Install

```
ln -s "$PWD/codex-reset" ~/.local/bin/codex-reset
```

(Or any directory already on your `PATH`. `~/.local/bin` is the conventional choice.)

## Requirements

- Python 3.8+
- A signed-in Codex install (`~/.codex/auth.json` must exist)

## Notes

- Stateless: every invocation hits the API fresh. No cache, no background polling.
- The original app also tracks snapshot staleness and urgency nudges; this CLI intentionally skips that.
- If you get HTTP 401/403, re-sign in to Codex and retry. A 429 prints the `Retry-After` value.
