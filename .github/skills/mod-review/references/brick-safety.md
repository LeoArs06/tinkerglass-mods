# Brick safety

The goggles have no recovery partition and no known way to reflash them. "Bricked" means they no
longer boot. Authoritative: `platform/docs/safety.md` (invariants I1-I12) and `platform/AGENTS.md`.

Flag every instance below as `category: brick`. Severity `blocker` unless noted.

## Files and partitions

- Any write, rename, unlink, `chmod`/`chown`/`chcon`, bind or remount involving `/system`, `/vendor`,
  `/boot`, `/cache`, `/dev/block/*`, `/dev/mtd*`, or boot slot and bootloader state. `/system` is
  dm-verity with `restart_on_corruption`: one write is permanent damage.
- Only `tgd` writes `/vendor`, and only while committing, cleaning up, rolling back or uninstalling.
  A mod must not touch `/vendor` at all.
- Writes outside the paths the SDK hands out (`h->path()`, `$TG_RUN_ROOT`, the mod's own `data/<id>/`
  and `config/<id>.conf`). Hard-coded device paths are a finding (`major`).
- Raw device access: `dd`, `/dev/mem`, `/dev/kmem`, `/dev/mtd*`, block devices, `mount`, `losetup`.
  `/dev/mem` belongs to `tgd`'s one SELinux write (I8); any other use is a blocker.
- Unlinking or replacing a file a running process executes or maps (the mod's own `.so` or
  program included).
- Creating directories outside the tree `tgd` owns (the ADB shell's umask is 000).
- Boot: touching `boot.rc`, init `.rc` files, `/cache/upgrade_test/`, `setprop` outside the mod's
  own properties, `reboot`, `svc`, `stop`/`start` of DJI services, `dji_upgrade`.

## Hardware

- Running or copying DJI's self-test and production scripts: `test_fan*.sh`, `temperature_get_soc.sh`,
  `sis_test*.sh`, `dji_production_check_*`, `get_temperature.sh`. They write PWM, OMC and sensor
  registers.
- Writing PWM, fan, OMC, sensor, radio or MCU registers or commands; talking to the MCU/router
  directly.
- The MCU head-attitude stream (`0x15/0x31` to `imu:2`): only `core.hub` switches it. A mod that
  starts it itself, or does not stop it on every exit path, floods `/blackbox` with router errors
  (unbounded flash writes). A mod must subscribe through `tg_hub.h`.
- The radio's RAM (`build.images`) is changed only by the `analog` mod. Any other mod shipping a
  code image for another processor needs very close reading: what it can transmit and how it
  restores DJI's firmware.
- Kernel: loading modules, `insmod`, writing `/proc/sys`, `/sys` knobs for clocks, voltage,
  thermal or power (`major` at least; `blocker` for thermal or voltage limits).

## Flash wear and stability

- Unbounded or per-frame writes to flash (logs, files, `/blackbox`); the platform log is ring-buffered
  and rate-limited (I7). Use `TG_LOG`, not own log files. `major`.
- Files that grow without bound in `data/<id>/`, or huge writes at start. `major`.
- Any failure path that leaves the stock UI broken: every failure of our code must end with stock
  `dji_glasses` running (I3).

## Code inside `dji_glasses` (`build.preload`)

A crash here takes the whole UI down; three crashes in 120 s send the goggles to the stock menu, a
hang can look like a boot failure.

- Constructors (`__attribute__((constructor))`, static initialisers): all init belongs in `tg_mod_init`. `major`.
- Blocking I/O, sleeping, network calls, long computation or locks on the UI's threads. `major`.
- Interposed libc functions (`open`, `openat`, `read`, `ioctl`, `dlopen`...) that assume `tg_mod_init`
  ran: `dji_glasses`' children inherit `LD_PRELOAD`, so the real function must be resolved lazily and
  the hook must pass through when uninitialised. `major`.
- Interposing without `"cflags": ["-U_FORTIFY_SOURCE"]` (bionic fortify clashes). `minor`.
- Spawning children that inherit `LD_PRELOAD`, or setting `LD_PRELOAD` for anything but what `tgd` does. `major`.
- `tg_mod_init` returning failure on a normal path, or doing work that can take long: start becomes unhealthy (35 s limit). `major`.
- Ignoring `h->path()`, spawning processes through `system()`/`popen()` with data from files or config
  (also `malicious`/injection).

## Programs (`build.bins`) and panels

- Programs run as their own processes started from a menu entry: check that they exit cleanly, do not
  respawn or detach and survive the session, and do not wait on or kill DJI processes.
- Killing or signalling processes that are not the mod's own (`kill`, `pkill`, `killall`, `ptrace`),
  especially `dji_glasses`, `dji_sys`, `adbd`, `init`, `tgd`.
- Holding the GUI lease (`display/gui_hide`) without releasing it on every exit path.

## What is not a problem

Reading from the goggles, drawing through the platform's display service, adding menu entries,
reading and writing its own `config/<id>.conf` and `data/<id>/`, using the services in `tg.h` and
`tg_hub.h`, and network use the mod discloses and the user starts.
