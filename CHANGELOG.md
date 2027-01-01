# Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This project uses [Calendar Versioning](https://calver.org/) (`YYYY.M.MICRO`).

## [2027.1.2]

### Changed
- Built with Stowage 0.79.0 (was 0.78.0).

## [2027.1.1]

### Changed
- Built with Stowage 0.78.0 (was 0.76.1).

## [2026.12.13]

### Fixed
- A new install starts: SearXNG runs as its own user (977), which may write its settings directory. It ran as
  root without root's rights, and only an install made before 2026.12.6 started.

## [2026.12.12]

### Changed
- Releases are signed by this repository's GitHub workflow alone, with no key kept anywhere. An install of
  2026.12.10 or earlier upgrades to 2026.12.11 first (`upgrade --version 2026.12.11`), then to this release.

## [2026.12.11]

### Changed
- Built with Stowage 0.76.1 (was 0.76.0).
- Releases are built and published by this repository's GitHub workflow, and signed by it as well as by the
  release key. An install on this release trusts both. Later releases will be signed by the workflow alone: an
  install on an earlier release upgrades to this one first.

## [2026.12.10]

### Changed
- Built with Stowage 0.76.0 (was 0.75.0).

## [2026.12.9]

### Changed
- Built with Stowage 0.75.0 (was 0.74.0).

### Fixed
- The installed `ssai-searxng-stow` works on its own install wherever you run it from. Before, running the installer
  again inside the install directory made a second install inside it.

## [2026.12.8]

### Changed
- Built with Stowage 0.74.0 (was 0.73.1).

### Security
- The HTTPS front carries BusyBox 1.37.0-r35, which fixes CVE-2026-124747 and CVE-2026-38755. They are no
  longer accepted findings: `audit` shows none.

## [2026.12.7]

### Security
- Two BusyBox advisories in the HTTPS front, CVE-2026-124747 (its `wget` resuming an FTP download)
  and CVE-2026-38755 (its shell, on crafted input), are accepted until 2027-01-31: the front runs
  only Caddy, so neither can be reached. `audit` shows them as accepted, with the reason.

## [2026.12.6]

### Fixed
- An upgraded install now runs its release's settings. Before, it kept the settings of its first
  install, so the Wikipedia fix of 2026.12.4 reached new installs only: on an upgraded one, the
  Wikipedia, Wikidata and OpenStreetMap engines were still missing.

## [2026.12.5]

### Changed
- Built with Stowage 0.73.1 (was 0.73.0). Only a command that chooses a release checks for a newer
  one: `status`, `provision`, `secrets` and the other commands on the release you run do not. On
  Kubernetes, `k8s provision`, `k8s secrets`, `k8s kit` and a `k8s upgrade` that changes the running
  release refuse another release's `ssai-searxng.sh` and print the line that fetches the installer
  of the release the cluster runs.

## [2026.12.4]

### Changed
- SearXNG 2026.12.16 (was 2026.12.4), with its engines' latest fixes.
- Built with Stowage 0.73.0 (was 0.64.0). `ssai-searxng.sh` refuses to run when a newer release
  exists, and prints the command that fetches the current installer. `audit` lists each
  artifact's advisories in a table. The front carries BusyBox 1.37.0-r34 (CVE-2026-38753,
  CVE-2026-38754).

### Fixed
- Wikipedia results are back. SearXNG registers its Wikipedia engine only when the instance names
  a contact, which the image now does.

## [2026.12.3]

### Changed
- Built with Stowage 0.64.0 (was 0.58.2); the installer moves with it.
- **BREAKING:** this release is signed with the P-384 release key `keys/release-2027-p384.pub`
  alone; installs no longer trust `release-2026`. An install on 2026.12.1 or later (which trusts
  both keys) upgrades as usual; an earlier one upgrades to 2026.12.2 first.

## [2026.12.2]

### Changed
- Built with Stowage 0.58.2 (was 0.58.0): its own release checksums are signed with an ECDSA P-384
  key and SHA-384. Installs and upgrades are unchanged.

## [2026.12.1]

### Changed
- SearXNG 2026.12.4 (was 2026.11.13), with its engines' latest fixes: DuckDuckGo, Startpage,
  Google, Brave and Mwmbl.
- Built with Stowage 0.58.0 (was 0.37.0): the installer and its front move with it. The installer
  image holds one `ssai-searxng-stow` per platform: an install still runs on a linux/amd64 host,
  while an arm64 or Mac machine runs `k8s`, `describe` and `script` with its own. The front also
  offers the P-384 key exchange; a new install in the `internal` TLS mode gets a P-384 local CA
  named for itself; the searxng container is given `STOWAGE_SHAPE`.

### Security
- CPython 3.14.10 (was 3.14.8 in upstream's image), Void's current build, in place of upstream's
  interpreter: adds the ssl module's denylist of the compromised eMudhra certificates
  (CVE-2026-115557) and the other 3.14.9 and 3.14.10 fixes. SearXNG and its dependencies are
  upstream's, unchanged.
- Installs trust a second release key, the P-384 `keys/release-2027-p384.pub`, beside
  `release-2026`, which still signs this release: the overlap before a later release is signed by
  the new key.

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
