# Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This project uses [Calendar Versioning](https://calver.org/) (`YYYY.M.MICRO`).

## [2026.11.1]

### Changed
- SearXNG 2026.11.13 (was 2026.10.15), with its engines' latest fixes.
- Built with Stowage 0.37.0: the installer and its front move with it (a non-root front,
  `ssai-searxng-stow --version`, `describe`, `status --json`, `updates`).
- Kubernetes: the pod takes the network settings `k8s install --unsafe-sysctls` sets.

### Security
- Every release is scanned before it is published, with its SBOMs signed: a fixable high or
  critical vulnerability refuses it.
- Accepted until 2026-12-15: CVE-2026-115557 in the Python of upstream's image, which no SearXNG
  image fixes yet (its ssl module lacks the denylist of the compromised eMudhra certificates).

## [2026.10.1]

### Added
- The ssai-searxng extension: SearXNG serving its JSON API, for a gateway's web search. Installed on Docker or Kubernetes with
  `ssai-searxng-stow`, which prints the endpoint to give the gateway's install
  (`--set SEARCH_URL=…`).
