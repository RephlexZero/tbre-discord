# tbre-discord

The TBRe Discord server, as code. [`server.yaml`](server.yaml) is the whole
server: roles, categories, channels, forum tags and permissions.
[concord](https://github.com/RephlexZero/concord) keeps Discord in sync with it.

## Changing the server

1. Edit `server.yaml` on a branch and open a pull request.
2. CI comments the plan: exactly what will change on Discord. Check it.
3. Merge. CI applies the plan and commits the updated `concord.lock.json`.

Don't change roles, channels or permissions in Discord's settings: the daily
drift check fails when the server and `server.yaml` disagree. (Members, their
roles, emoji and server settings aren't managed; change those in Discord.)

## Rules of thumb

- **Keys are identity.** Change `name:` to rename something; keep its `key:`,
  or concord treats it as a new channel and the old one as unmanaged.
- Permissions belong on roles and categories. Channels stay synced unless
  they say otherwise.
- Every text channel gets a `topic`; every forum gets `guidelines` and tags.

## Running it locally

```sh
cargo install --git https://github.com/RephlexZero/concord --locked
echo "DISCORD_TOKEN=..." > .env        # the bot token; git-ignored
concord plan -f server.yaml
concord apply -f server.yaml --simulate
```

## Setup (already done)

- Bot: the "Concord" application, invited with Administrator; its role sits
  at the top of the role list.
- Secret: `DISCORD_TOKEN` (Settings → Secrets and variables → Actions).
- Optional: required reviewers on the `discord` environment, so each apply
  waits for approval.
- Backups: each apply keeps a snapshot of the server from before it as a
  workflow artifact for 90 days.
