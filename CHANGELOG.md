# Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This project uses [Calendar Versioning](https://calver.org/) (`YYYY.M.MICRO`).

## [2026.10.1]

### Added
- The ssai-searxng extension: SearXNG serving its JSON API, for a gateway's web search. Installed on Docker or Kubernetes with
  `ssai-searxng-stow`, which prints the endpoint to give the gateway's install
  (`--set SEARCH_URL=…`).
