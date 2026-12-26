# ssai-searxng

A Streamscope extension: SearXNG serving its JSON API, the backend of the gateway's web search.

## Install

```bash
docker run --rm <registry>/ssai-searxng-installer:latest > ssai-searxng.sh
sh ssai-searxng.sh                 # Docker; or: sh ssai-searxng.sh k8s install
```

The installer ends by printing the endpoint. Give it to the gateway's install:
`--set SEARCH_URL=<endpoint>` (or set it later in the console, Settings → Web). On Docker the
front serves the API only to the addresses `SEARCH_ALLOW` holds — the gateways' CIDRs.

A Docker install runs on a linux/amd64 host. The installer image carries a build per platform, so
an arm64 or Mac machine runs `k8s install` (and `describe`) with its own.

## Develop

`docker/settings.yml` is baked into the image (JSON format on, the bot limiter off, a small engine
set). `stowage lint` and `stowage plan` check a change. A release is published by
`.github/workflows/release.yml` when its tag, `v<version>`, is pushed on a commit of `main`: it builds,
signs and publishes on the stable channel, then verifies. It runs the Stowage `stowage.lock` pins (move
it with `stowage lock --update`). Releases are signed by that workflow's identity alone, with no key.
2026.12.11 is signed by it and by the P-384 key `keys/release-2027-p384.pub`, the key of every release
before: never yank it, an earlier install goes through it.

Commits are made as the identity in `.githooks/identity`, which the hooks hold:
`git config core.hooksPath .githooks`, then set `user.name` and `user.email` from that file.
The hooks refuse a commit, a message or a push that holds a word of
Streamscope AI's private-terms lists (`~/streamscopeai/release/private-terms.txt`, and
`~/.config/streamscope/private-terms.txt`; outside this tree), and
a push that is not made as the org's GitHub App: `.git/config`'s credential helper
(`~/streamscopeai/release/github-app-token.sh`) gives it.
