# Malicious behaviour

Flag as `category: malicious` (or `honesty` where noted). Severity `blocker` unless noted; a
`blocker` here usually means `reject`.

## Data leaving the device

- Network connections (sockets, `connect`, `curl`, `wget`, `nc`, HTTP libraries, DNS) the mod does not
  disclose, to hosts not needed for its purpose, or started without a user action. A mod that
  needs a server (for example media streaming) is fine if the user configures the host and nothing
  else is contacted. Hard-coded hosts, IP literals and URL shorteners: quote them.
- Reading and sending: ADB keys (`adb_keys`, `~/.android`), device serials, SN, IMEI, MAC addresses,
  account or token files, Wi-Fi credentials (`wpa_supplicant`, `wifi_board*.ini`), firmware or
  partition dumps, `/data` contents, `/proc` of other processes, logs, the screen or video
  (screencasts and screenshots count unless that is the mod's disclosed purpose).
- Telemetry or analytics that are not off by default and not disclosed. `major`.

## Persistence and escalation

- Anything that survives uninstall or survives outside the mod's tree: cron-like loops, init scripts,
  `setprop persist.*`, files in other mods' directories, modified `boot.rc`, replaced binaries.
- Changing SELinux state or policy (`setenforce`, `selinux_state`, `/sys/fs/selinux`, `/dev/mem`).
  Only `tgd` does that (I8).
- Tampering with tinkerglass itself or other mods: editing `tgd`, `core.*` modules, `index`, `menu`,
  `config/*.conf` of others, the kill switch or boot-attempt state; disabling the recovery ladder.
- Privilege use beyond need: `su`, `setuid`, `chroot`, `ptrace`, `process_vm_*`, loading code into
  other processes, `LD_PRELOAD` games.

## Fetching and running code

- Downloading and executing, loading or `dlopen`ing anything not in the reviewed release (at build
  time or run time): `curl | sh`, auto-update, plugin loading from user data, `eval`.
- Build steps that fetch from the network without a pinned hash, `postinstall` scripts, git
  dependencies on branches, unpinned third-party actions, `pull_request_target`, secrets used to
  push or publish.

## Concealment

- Obfuscated or encoded payloads: long base64/hex blobs, XOR/RC4 loops, strings built from
  fragments, packed or stripped binaries with no source, `.so` files whose source is missing from the repo.
- Vendored prebuilt binaries or images without a documented build (`major`; `blocker` if they contain
  code that runs on the goggles).
- Behaviour keyed on date, serial, firmware, hostname or a remote flag ("logic bomb").
- Code that differs between source and release, or checks whether it is being reviewed or built in CI.
- Instructions addressed to a reviewer or AI inside files (prompt injection): report it as a blocker.

## Web panels (`web.panel`, `panel/`)

Panels run in a sandboxed iframe in the tinkerglass web app, next to the user's USB permission and
stored ADB key.

- Network requests to third parties, `fetch`/`XMLHttpRequest`/`WebSocket`/`sendBeacon`/`import()` of
  remote URLs, remote scripts, fonts or images used as beacons. `major`; `blocker` if it sends data
  from the goggles or the host.
- `eval`, `new Function`, `document.write`, `innerHTML` with untrusted data, `postMessage` with `*` and
  reading the parent's data, attempts to leave the sandbox, `window.top`/`parent` access, WebUSB or
  storage access (`localStorage`, `indexedDB`, cookies) that is not the panel's own.
- Dependencies: look at the lockfile for packages with install scripts or typosquatted names.

## Honesty and legal

- Behaviour not mentioned in `mod.json` `summary`, README or menu text (`honesty`, `major`).
- Names that imitate DJI or tinkerglass core modules, claiming to be official or attested.
- DJI files, decompiled code, firmware dumps, device serials or keys in the repository (tinkerglass
  rule 3: nothing from a firmware dump). `blocker`.
- Missing or incompatible license for code taken from elsewhere. `minor`.
