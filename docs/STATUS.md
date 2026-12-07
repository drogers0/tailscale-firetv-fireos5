# Status — WORKING

Last updated 2026-12-07.

The Tailscale release pinned in `scripts/build.sh` (`PINNED_REF`) builds for **Fire OS 5 /
Android 5.1 / API 22** with compatibility patches and passes tiers 0-2 in CI. Device-verified
on 1.98.8, where it **routes traffic through an exit node**. On the emulator, 1.104.5 passed
tier 3, and so did 1.106.4 with its emulator-to-host ping skipped: the test tailnet's policy
now blocks that ping, which fails on 1.104.5 too.

---

## Verified end-to-end

On a Fire TV Stick 2nd gen (`AFTT`, Fire OS 5.2.9.5, Mali-450 / GLES 2.0), running 1.98.8:

| | |
|---|---|
| Builds at `MIN_SDK=22` | ✅ `gomobile bind -androidapi 22` included |
| Installs on API 22 | ✅ versionCode 468, targetSdk 35 |
| Compose UI on GLES 2.0 | ✅ |
| Login | ✅ persists across restarts |
| Tunnel | ✅ `tun0`, `100.64.0.10` |
| DERP relay | ✅ `derp-16 (mia)`, ~72 ms |
| Online to control plane | ✅ no "offline" marker |
| Health warnings | ✅ clear |
| Peer list | ✅ `Peers=6`, grouped by user |
| **Exit node** | ✅ **`exit-node-host.othernet.ts.net`** |
| **Traffic through exit node** | ✅ **1 MB download → 1,113,884 bytes over `tun0`** |
| Survives reboot | ⚠️ patch 0008 added, not yet verified on this device — see below |

> [!TIP]
> **Measuring exit-node routing:** public egress IP is an unreliable check — if the exit
> node sits behind the same internet connection, both ends report the same address. Use the
> tunnel byte counters instead. Without an exit node selected, public-internet traffic never
> traverses the tunnel at all. The tunnel is the `UP` `tunN` with a `100.x` address; it can be
> `tun1` after a reconnect, so look it up first:
>
> ```sh
> t=$(adb shell netcfg | awk '$1 ~ /^tun[0-9]+$/ && $2 == "UP" && $3 ~ /^100\./ {print $1; exit}')
> adb shell cat /sys/class/net/$t/statistics/rx_bytes
> adb shell curl -s -o /dev/null -w '%{size_download}\n' http://speedtest.tele2.net/1MB.zip
> adb shell cat /sys/class/net/$t/statistics/rx_bytes
> ```

## Reboot behaviour

**Without patch 0008, the VPN does not come up by itself after a reboot.** The app process
is started (by WorkManager's `RescheduleReceiver`) but no tunnel is established.

This is upstream behaviour, not a patch gap: Tailscale's Android manifest declares **no
`BOOT_COMPLETED` receiver** — the `RECEIVE_BOOT_COMPLETED` permission comes from
WorkManager. Upstream relies on Android's **always-on VPN**, which is API 24+ and
unavailable here (`settings get secure always_on_vpn_app` returns `null` on Fire OS 5).

**0008** adds that receiver below API 24. It reconnects only if the VPN was left on and
consent is still granted, and needs one app launch after install or a force-stop.
On the API 22 emulator, tier 3 checks both cases, a reboot while connected and a disconnect
followed by a reboot ([TESTING.md](TESTING.md)); the Fire TV itself is still unverified, and the
check is on the release checklist.

> [!TIP]
> **Workaround:** open the Tailscale app once after a reboot. Everything else persists —
> login, chosen exit node, prefs. Verified: after a cold boot, launching the app restored
> the tunnel and exit-node routing (1,116,625 bytes over `tun0`) with no reconfiguration.

## Build

```sh
make build          # PINNED_REF, at MIN_SDK=22
```

~12 s incremental, a few minutes cold. Patches apply automatically; the build hard-fails
if any does not.

## Patches

| # | Fixes | API | Rule |
|---|---|---|---|
| 0001 | `NotificationChannel`, unguarded in `App.onCreate()` | 26 | Guard |
| 0002 | `QuickToggleService : TileService`, 2 call sites; `@RequiresApi` so lint enforces the guards; manifest `tools:targetApi` | 24 | Guard |
| 0003 | `getForegroundService` / `startForegroundService`, 2 sites | 26 | Substitute |
| 0004 | `Network.bindSocket` → `VpnService.protect(fd)` | 23 | Substitute |
| 0005 | JSON decode (`Notifier`, LocalAPI `Client`): `decodeFromString`, not `decodeFromStream`; build.sh rejects any new stream decode | ≤23 | Substitute |
| 0007 | `coreLibraryDesugaring` for `java.time` | 26 | Substitute |
| 0008 | `BOOT_COMPLETED` receiver, standing in for always-on VPN | 24 | Substitute |
| 0009 | `getActiveNetwork` in the VPN-conflict check → `getAllNetworks` below 23 | 23 | Substitute |
| 0010 | read the initial network state in `NetworkChangeCallback.onAvailable` | 26 | Substitute |
| 0011 | `Notification.Builder(Context, String)` in `StartVPNWorker` → `NotificationCompat` | 26 | Substitute |
| 0012 | drop the debug-only `integration.LOGIN` broadcast (exported, no permission) | — | Security fix |
| 0013 | `Network.getNetworkHandle` in `NetworkChangeCallback` → `hashCode()` (netId × 11) below 23; uses 0010's `Build` import | 23 | Substitute |
| 0014 | eight AndroidX libraries (the Compose BOM among them), Coil and Vico pinned to their newest API-22 releases | 23-24 | Substitute |
| 0015 | upstream's ping chart ported to Vico 2.3.6's API | 23 | Substitute |

Upstream runs at minSdk 26, so the guards and older-API fallbacks these devices need were
dropped over time; 0001-0004, 0007 and 0009-0011 restore them, and 0013 adds one to new
API-23 code. The rest are not that: **0005** works around a platform bug Google fixed at
API 24, **0008** adds what upstream gets from always-on VPN, **0012** is a security fix for
this repo's debug builds, and **0014** and **0015** keep the libraries on releases that still
run at API 22 (below).

Upstream's launcher shortcuts (from 1.106, API 25) need no patch: below API 25 the launcher
ignores them, and their `AutomationActivity` still takes `CONNECT_VPN` and `DISCONNECT_VPN`.

Netmap disk caching is off, as upstream ships it: the native library is built with
upstream's `GOMOBILE_BUILD_TAGS`.

An upstream race, most likely at boot and not specific to API 22, so not patched: a default
network that arrives between `newBuilder()`'s read of `cachedDefaultNetwork` and `establish()` is
missed, and apps routed through the VPN see no network until the default network changes again.

### 0005 is the interesting one

```
IllegalArgumentException: Bad position (limit 16261): -118
```

A defect in Android's own `CharsetDecoderICU`, which `decodeFromStream` reaches through —
not a Tailscale bug. `CharsetReader.doRead()` hands the decoder a `CharBuffer` built with
`CharBuffer.wrap(...).slice()`, so its `arrayOffset()` is non-zero. On API ≤ 23,
`CharsetDecoderICU.setPosition()` computes `position + outputOffset - arrayOffset()`, lands
on a negative value, and `Buffer.position()` rejects it. Fixed in Android at API 24;
`decodeFromString` is the workaround below that
([kotlinx.serialization#2457](https://github.com/Kotlin/kotlinx.serialization/issues/2457)).

The slice only appears on the second trip through the decode loop, so the payload has to
exceed the 16 KB internal buffer. **Size alone is the trigger** — the content does not
matter, and the offsets in the message vary between runs. Only the netmap notification is
that large (28 KB here); State and Prefs are small and always decoded fine, so **peers
silently never arrived while everything else worked**. The exception escaped the Go
callback and the entire notification was dropped, with no error anywhere.

From 1.104.5 the peer list arrives as deltas. `InitialStatus` comes before the backend is
`Running` and carries no peers; the first `PeersChanged` update carries every peer and is the
notification that can cross 16 KB on a large tailnet. Upstream now catches a failed decode
and logs `failed to process IPN notification`.

Upstream never meets this — it ships minSdk 26, above the API 24 fix. kotlinx.serialization
became exposed only in 1.5.0, when `CharsetReader` was added as an optimization; Tailscale
pins 1.12.0.

### 0014 and 0015 — the library floor

From 1.106 upstream uses library releases that declare minSdk 23 or 24, so they may call
those APIs without a version check: Compose BOM 2026.09, core 1.19, activity 1.13, lifecycle
2.11, fragment 1.9, browser 1.10, navigation 2.10, WorkManager 2.12, Coil 3.6 and Vico 3. For
example, core 1.19's `ContextCompat.getSystemService` calls `Context.getSystemService(Class)`
(API 23) directly, so forcing them past the manifest merger builds an APK that fails on API 22.

0014 pins each of those to its newest release that still declares minSdk 21-22. Compose BOM
2025.11.01 is Compose 1.9.5 with material3 1.4.0, the material3 upstream ships. No upstream
source needed changing for the older libraries except the ping chart: every Vico 3 release
needs Compose 1.10+, so 0015 ports upstream's chart to Vico 2.3.6 with the same settings
(range, layer padding, gradient fill, cubic line, axes, their label padding and formats). Vico
2 fixes a chart at 200 dp where Vico 3 gives the plot 192 dp and adds the axes, so 0015 sizes
the chart from its axis labels' font metrics to give the plot 192 dp. Vico 2's labels keep
their font padding, so the axes, and the chart, come out 3-4 dp taller.

What is missing is whatever the newer library releases fixed or added; no user-visible
difference is known.

A bump that changes a `[versions]` line in or next to 0014's pins stops at 0014 in tier 0,
and one that changes `PingView.kt` stops at 0015; see
[RELEASING.md](RELEASING.md#when-the-bot-cannot-bump).

### 0004 — the connectivity fix

`bindSocketToNetwork()` failed two ways on API 22: only `onAvailable` fires below API 26,
so `cachedDefaultNetwork` stayed null (fixed by 0010), and `Network.bindSocket(FileDescriptor)`
is API 23 regardless — a `NoSuchMethodError`, which the surrounding `catch (Exception)`
would not have caught. Fixed with `VpnService.protect(fd)` (API 14), the platform's own
mechanism for keeping a VPN app's sockets outside its tunnel. Upstream never needs it
because `bindSocket` is strictly better at API 23+.

## Setting an exit node

The UI picker works. To do it from a shell:

```sh
adb shell am broadcast -a com.tailscale.ipn.USE_EXIT_NODE \
  -n com.tailscale.ipn/.IPNReceiver \
  --es exitNode 'exit-node-host.othernet.ts.net' --ez allowLanAccess true
```

> [!IMPORTANT]
> The name must match `displayName` (`ComputedName ?: Name`) **exactly** — for a shared
> node that is the full FQDN, not the short hostname. A mismatch fails silently apart from
> a notification.

Routes only take effect once the tunnel is re-established, so reconnect afterwards:

```sh
adb shell am broadcast -a com.tailscale.ipn.DISCONNECT_VPN -n com.tailscale.ipn/.IPNReceiver
adb shell am broadcast -a com.tailscale.ipn.CONNECT_VPN    -n com.tailscale.ipn/.IPNReceiver
```

Confirm with `ip route show table <vpn table>` — expect ~46 routes on the tunnel's `tunN`
splitting `0.0.0.0/0` (`0.0.0.0/5`, `8.0.0.0/7`, `32.0.0.0/3`, `64.0.0.0/2`, …) with the local
LAN carved out when `allowLanAccess=true`. The table number changes between installs; find it
via `ip rule`.

## Signing

Releases are signed in CI by `.github/workflows/release.yml` (see [RELEASING.md](RELEASING.md)),
with a durable key so published APKs form a coherent upgrade chain. Gradle's default debug key
is generated per-machine, so without this two people building the same commit produce APKs
that cannot upgrade over one another.

Signer: `CN=tailscale-firetv-fireos5`, SHA-256 `b6e56d68…53b5`, pinned in full as `CERT_SHA256`
in `scripts/sign-apk.sh`, which refuses any other key.

To sign locally (a test, or with the key backup below):

```sh
./scripts/build.sh
./scripts/sign-apk.sh          # signs the newest APK in dist/, refreshes the .sha256
```

A later build of the same version refuses to overwrite the signed APK; move it out of `dist/`
first, or build with `DIST=<dir>` (see BUILD.md, "Signing").

The signing key is **deliberately not in this repo.** A public repo would expose the
encrypted blob to indefinite offline attack, and a signing key is a one-way door — once
published it can never be un-published.

It lives in two places instead:

| Where | Purpose |
|---|---|
| GitHub repo secrets — `TS_KEYSTORE_BASE64`, `TS_KEYSTORE_PASSWORD`, `TS_KEY_ALIAS` | CI signing |
| `~/.keystores/tailscale-firetv-release.{jks,pass}` (mode 0600) + password manager | the recoverable backup |

`sign-apk.sh` resolves the keystore as `TS_KEYSTORE_BASE64` → local `.jks`, and the
passphrase as `TS_KEYSTORE_PASSWORD` → macOS Keychain (`tailscale-firetv-release`/`firetv`)
→ password file → prompt. The same script works locally and in CI.

> [!CAUTION]
> **GitHub secrets are write-only.** They cannot be read back. **The local keystore is the
> only recoverable copy** — back it up to a password manager. Losing it means every future
> release breaks in-place upgrades and the signing identity has to be rotated.

Store the passphrase on a new machine with:

```sh
security add-generic-password -U -s tailscale-firetv-release -a firetv -w
```

We re-sign the debug-built APK rather than building the `release` variant, because that
variant enables `minifyEnabled` + `shrinkResources`, and ProGuard is a genuine risk to
kotlinx.serialization and the gomobile JNI bindings. Re-signing ships the exact bytes we
tested. The APK therefore stays **debuggable**, which is also what makes `run-as` log
reading possible.

## Reading the Go-side logs

Tailscale's Go logs never reach logcat. The APK is a **debug** build
(`android:debuggable=true`), so:

```sh
adb shell run-as com.tailscale.ipn cat files/ipn.log..log1.txt
```

JSON-per-line logtail records; they rotate fast, so pull promptly. This is the only way to
see netmap, DERP, `wgcfg` and socket-binding activity. Kotlin crashes still go to logcat.

## Gotcha: poison-pill work items

A WorkManager job that crashes the app is persisted and re-run on **every** start, so one bad
broadcast becomes a crash loop.

Up to 1.104, a `USE_EXIT_NODE` broadcast **with no `exitNode`** did this through upstream's
`UseExitNodeWorker`: the worker never finished, and, run before libtailscale had started, it
crashed on an uninitialized LocalAPI reference. Upstream fixed both in 1.106 (#848: the worker
completes; #900: each LocalAPI request starts the backend if needed). Verified on the API 22
emulator at 1.106.4: an empty broadcast before the first launch ends `Worker result SUCCESS`,
and the next boot is clean.

If a job does crash-loop, clear the jobs without losing the login. The `sh -c` matters: without
it the device shell expands the glob as the shell user, which cannot list the app's files, and
nothing is deleted.

```sh
adb shell am force-stop com.tailscale.ipn
adb shell "run-as com.tailscale.ipn sh -c 'rm -f databases/androidx.work.workdb*'"
```

`files/profile-data` holds the login and is untouched. Verified on the API 22 emulator at
1.104.5: after an empty broadcast had crashed three boots, two clean ones. Clearing the app's
data (`adb shell pm clear com.tailscale.ipn`) or uninstalling also removes the jobs, but logs
out; an `adb install -r` over the top keeps them.

## Device under test

Fire TV Stick 2nd gen — `AFTT` / `tank`, retail **LY73PR**, Fire OS 5.2.9.5, Android 5.1.1
(API 22), armeabi-v7a, Mali-450 (GLES 2.0), 1920x1080 @ 320 dpi, 895 MB RAM.

## Possible follow-ups

Everything needed works. Optional polish:

1. Below API 23, 0004's `protect()` keeps sockets out of the tunnel but cannot pin them to
   a network. Equivalent on a single-uplink device; would matter on multi-uplink.
2. Launch is slow, 5-7 s to first frame, on this hardware.
