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

## Develop

`docker/settings.yml` is baked into the image (JSON format on, the bot limiter off, a small engine
set). `stowage -C . lint`, then `stowage ship --channel dev`.

Commits are made as the identity in `.githooks/identity`, which the hooks hold:
`git config core.hooksPath .githooks`, then set `user.name` and `user.email` from that file.
