# Boom — Root-Cause Fix Report

**Date:** December 27, 2026  
**Target setup:** HP (`Intel(R) Ethernet Connection (13) I219-V`, 1 Gbps) ↔ Lenovo T490s (USB 2.0 Ethernet adapter, 100 Mbps)  
**Published build:** `publish\win-x64\Boom.exe` (`61,556,687` bytes, self-contained single-file `win-x64`, Release)

---

## 1. Problems Investigated & Exact Root Causes

### Problem 1: HP repeats `"Only one usage of each socket address..."` every 2 s and says `"no IP address"` although it has one

**Root causes confirmed in code and live process check:**
1. **No single-instance protection (`src\Boom.App\App.xaml.cs`):** `App` was empty (`public partial class App : Application {}`), so two `Boom.exe` instances could run at the same time. (During investigation, a live `Boom` process, PID `8068`, was already running from `5:09:17 PM`.)
2. **UDP `ReuseAddress = true` masked conflicts while TCP failed (`src\Boom.Net\BoomLinkEngine.cs`):** `CreateBinding()` set `SocketOptionName.ReuseAddress = true` on the UDP discovery socket (`45789`), so a second instance's UDP bind succeeded silently, while its TCP listener bind (`45790`) threw `SocketError.AddressAlreadyInUse` (`"Only one usage of each socket address..."`).
3. **2-second infinite retry/spam loop (`src\Boom.Net\BoomLinkEngine.cs`):** `MonitorLoopAsync` rescanned every `RescanIntervalMs = 2000`. Because `CreateBinding()` returned `null` on failure, `_bindings` remained empty, causing `RefreshAdapters()` to retry and log the same error every 2 seconds.
4. **Incomplete socket teardown & immediate rebind (`src\Boom.Net\BoomLinkEngine.cs`):**
   - `Binding.Dispose()` did not close sockets with `Close(0)`, did not wait briefly for the receive/accept loops to exit before rebinding the same IP:port, and did not dispose `Cts`.
   - `BoomLinkEngine.Dispose()` did not dispose `_cts` or `_wake`.
5. **Misleading `"no IP address"` UI message (`BoomLinkEngine.BuildStatusLocked()` & `MainWindow.ApplyStatus()`):** Whenever `_bindings.Count == 0 && _adapters.Any(a => a.IsConnected)`, Boom assumed the adapter lacked an IPv4 address—even when the adapter **had** an IPv4 address and `CreateBinding()` had actually failed due to a port conflict.

---

### Problem 2: HP finds Lenovo, TCP connects time out both ways (including manual IP), Lenovo often doesn't find HP

**Root causes confirmed in code and live system inspection:**
1. **Direct consequence of Problem 1 on the HP:**
   - When a second instance's TCP bind failed (`_bindings.Count == 0`), `TryDialAsync` returned immediately (`if (_bindings.Count == 0) return;`) — so **manual IP and auto-dial never even sent a TCP SYN** from that instance.
   - Because `udp` used `SO_REUSEADDR`, that instance could still receive Lenovo's broadcasts (HP "finds" Lenovo), while Windows delivered inbound/reply UDP unpredictably across sockets (Lenovo often didn't see HP) and TCP connections failed/timed out.
2. **Firewall diagnostics blind to BLOCK rules, `boom.exe`, and network profile (`src\Boom.Net\FirewallHelper.cs`):**
   - `InboundAllowed()` only checked allow rule name `"Boom"`, missing Windows' auto-created `"boom.exe"` rule (confirmed present on this HP with `Profiles: Public`).
   - It never checked for enabled **BLOCK** rules (which always override Allow rules in Windows Defender Firewall and cause silent timeouts).
   - It never checked or logged the active **network profile** (`Public`, `Private`, `Domain`). Note: on this HP, active `WiFi` is `Public`, and direct link-local Ethernet connections (`169.254.x.x`) also default to `Public`.
   - *(Live inspection on this HP found `Boom Direct Link (UDP)` and `Boom Direct Link (TCP)` Allow rules for `Domain,Private,Public`, `boom.exe` Allow rules for `Public`, and **0** Block rules matching Boom or ports `45789`/`45790`.)*
3. **Silent discovery & incoming TCP logging (`src\Boom.Net\BoomLinkEngine.cs`):**
   - `UdpSendLoopAsync`, `UdpReceiveLoopAsync`, and `SendUnicastReplyAsync` swallowed `SocketException`s without logging, and never logged discovery packets sent/received or rejected.
   - `HandleAcceptedAsync` did not log incoming TCP attempts until after handshake completion.
   - `TryDialAsync` logged only the very first failure per peer and never logged retries or hinted at firewall/profile checks on `TimedOut`.
4. **Stale/non-preferred IPv4 addresses (`src\Boom.Net\AdapterScanner.cs`):**
   - `AdapterScanner` did not prefer `DuplicateAddressDetectionState.Preferred` over `Tentative`/`Deprecated` addresses. *(On this HP while unplugged, `Ethernet` held `169.254.234.183` in `Deprecated` state, and virtual adapters held `Tentative` addresses.)*

---

### Additional Real Bugs Found During Verification Testing
1. **ThreadPool starvation during small-file bursts (`src\Boom.Net\TransferEngine.cs` & `BoomLinkEngine.cs`):**
   - Synchronous blocking small-file disk reader/writer loops ran inside `Task.Run(...)` on the .NET ThreadPool. Under heavy small-file NTFS churn (3,000 tiny files), blocking worker threads starved `ReadLoopAsync`/`HeartbeatLoopAsync`, triggering a false `"the other laptop stopped responding"` disconnect after 5 s.
   - **Fix:** Moved blocking small-file disk reader/writer workers to dedicated `TaskCreationOptions.LongRunning` threads (so blocking NTFS I/O can never starve socket/heartbeat threads) and increased the heartbeat response timeout during active transfers (`TransferPeerResponseTimeoutMs = 15000`, keeping `5000` when idle).
2. **Back-to-back transfer race (`src\Boom.Net\BoomLinkEngine.cs`):**
   - The receiver wrote `OpStreamAck` slightly before completing socket teardown and clearing `_activeTransfer`, causing an immediate back-to-back transfer offer (e.g., running the second speed test right after the first) to occasionally be rejected with `"Busy with another transfer."`
   - **Fix:** Added `WaitForAcceptWithBriefBusyRetryAsync` (up to 4 attempts, 250 ms apart when the peer replies `"Busy with another transfer."`).

---

## 2. Changes Made

| File | Summary of Changes |
| :--- | :--- |
| `src\Boom.App\App.xaml` | Removed `StartupUri` so single-instance check runs before `MainWindow` is constructed. |
| `src\Boom.App\App.xaml.cs` | Added named single-instance `Mutex` (`Global\BoomDirectCableTransfer-SingleInstance-v1`, falling back to `Local\...`), brings existing window to foreground, notifies user, exits cleanly, releases mutex on exit. |
| `src\Boom.App\AppSettings.cs` | Changed default `ConflictMode` to `ConflictMode.Rename` (`AutoAccept` already `false`, `StreamCount` already `0` / Auto). |
| `src\Boom.App\MainWindow.xaml` | Added `SlowLinkBanner` for links `< 1 Gbps`, updated `FirewallBannerText` name for accurate BLOCK-rule messaging, changed `ConflictCombo` default `SelectedIndex` to `"1"` (`Rename`). |
| `src\Boom.App\MainWindow.xaml.cs` | Shows actual IPv4 address + `"port error"` on `BindError` (never falsely says `"no IP address"`), displays `SlowLinkBanner` with adapter name & speed, logs active network profiles + firewall BLOCK rules + allow rules on startup and after clicking `Allow access`. |
| `src\Boom.Net\SocketDiagnostics.cs` | **New file:** Uses Windows `GetExtendedTcpTable` / `GetExtendedUdpTable` (`iphlpapi.dll`) to name the exact owning PID and process on `SocketError.AddressAlreadyInUse`. |
| `src\Boom.Net\FirewallHelper.cs` | Added `GetDiagnostics()` and `GetNetworkProfiles()` (PowerShell `Get-NetConnectionProfile` + `netsh advfirewall firewall show rule name=all verbose`); detects enabled BLOCK rules matching Boom, `boom.exe`, active exe path, or ports `45789`/`45790`; `InboundAllowed()` returns `false` if any inbound BLOCK rule matches. |
| `src\Boom.Net\AdapterScanner.cs` | Prefers `Preferred` IPv4 addresses over `Tentative`/`Deprecated` ones (guarded with `OperatingSystem.IsWindows()` for zero warnings). Continues filtering strictly to physical wired Ethernet adapters with a 6-byte non-zero MAC. |
| `src\Boom.Net\Models.cs` | Added `BindError` and `SlowLinkWarning` properties to `LinkStatus`. |
| `src\Boom.Net\TransferModels.cs` | Changed default `TransferOptions.ConflictMode` to `ConflictMode.Rename` (`StreamCount` defaults to `0` / Auto). |
| `src\Boom.Net\BoomLinkEngine.cs` | Set `ExclusiveAddressUse = true` on both UDP and TCP sockets (removed UDP `ReuseAddress`); clean `Close(0)`/`Dispose()` + brief loop-exit wait before rebind; `_bindErrors` tracking with 5 s retry backoff and 30 s log cooldown; accurate `BindError` status keeping the real IP; `< 1 Gbps` slow-link warning naming adapter, description, and speed; discovery sent/received/reply/rejected logging; incoming TCP attempt logging; richer dial timeout logging; accurate manual IP warning when no listener is ready; `DefaultConflictMode = ConflictMode.Rename`; removed duplicate `WaitingForAccept` progress emit; raised active-transfer heartbeat timeout to 15 s; added bounded busy-retry for back-to-back transfers; disposed `_cts` and `_wake` on shutdown. |
| `src\Boom.Net\TransferEngine.cs` | Moved blocking small-file disk reader/writer workers to `TaskCreationOptions.LongRunning` threads so NTFS I/O cannot starve socket/heartbeat threads. Confirmed zero app-side speed limits/sleeps. |
| `tests\Boom.Tests\Program.cs` | Added tests for default settings (`AutoAccept` off, `AskDestination` on, `Rename`, `Auto` streams), port-conflict diagnostics + non-spam retry + recovery + immediate port release on `Dispose()`, `< 1 Gbps` slow-link warning, and `FirewallHelper.GetDiagnostics`. |

---

## 3. Requirements Verification Checklist

- **One running instance only; closing it frees all ports:** Implemented via named `Mutex` in `App.xaml.cs`, `ExclusiveAddressUse = true` on UDP/TCP, and clean `Close(0)`/`Dispose()` verified by immediate exclusive rebind after `Dispose()` in `Boom.Tests`.
- **Accurate error messages:** `SocketDiagnostics` names protocol, IP, port, owning process, and PID; UI shows real IP + `"port error"` instead of `"no IP address"`.
- **Logging:** Logs discovery broadcasts sent, unicast replies sent, discovery packets received/rejected, incoming TCP attempts (accepted/rejected/timeout/error), outgoing dial attempts + errors, network profiles, and any firewall BLOCK rules for Boom.
- **No app-side speed limit:** Audited `TransferEngine.cs` — zero sleeps, rate caps, or throttles in the send/receive data paths. Buffers remain `4 MB` OS socket buffer + `1 MB` pooled stream buffer; default stream count is `Auto` (`4` streams for ≤ 1 Gbps, `6` for 2.5 Gbps, `8` for 5/10 Gbps); UI progress reporter runs separately at `100 ms` (10 Hz).
- **Warn when link `< 1 Gbps` and name adapter:** Logs warning and displays amber UI banner naming the adapter, description, and negotiated speed (e.g., `"Ethernet 2" (USB 2.0 Ethernet Adapter) ... 100 Mbps`).
- **Receive into `.part` files until verified:** Verified in `TransferEngine.cs` and tested against bad checksums (small & large chunk) and mid-stream disconnects — existing files stay untouched and 0 `.part` files remain.
- **Listen only on wired Ethernet:** Verified in `AdapterScanner.cs` and `BoomLinkEngine.cs` (binds strictly to scanned wired Ethernet IPv4 addresses, never `0.0.0.0`).
- **Auto-accept off:** Verified `false` in `BoomLinkEngine`, `AppSettings`, and `MainWindow.xaml`.
- **"If exists" defaults to `Rename`:** Updated in `TransferModels`, `BoomLinkEngine`, `AppSettings`, and `MainWindow.xaml`. *(Note: existing `%LOCALAPPDATA%\Boom\settings.json` on this HP still holds saved values `ConflictMode: 0` (`Overwrite`) and `StreamCount: 16` from an earlier run; change them in the UI or delete that file to reset to the new defaults `Rename` and `Auto`.)*

---

## 4. Build & Test Results

### Release Build (`Boom.sln`)
- `dotnet build Boom.sln -c Release --no-restore`: **Succeeded — 0 Warning(s), 0 Error(s)**.
- `dotnet publish src\Boom.App\Boom.App.csproj -c Release -r win-x64 --self-contained true ...`: **Succeeded** (`publish\win-x64\Boom.exe`, `61,556,687` bytes).

### Automated Suite (`tests\Boom.Tests\Program.cs` — **Loopback, single machine**)
All **16 checks passed**:
1. `[PASS]` XXH64 test vectors & streaming equivalence
2. `[PASS]` Path traversal safety checks
3. `[PASS]` Default settings (`AutoAccept` OFF, `AskDestination` ON, `Rename`, `Auto` streams)
4. `[PASS]` Port conflict diagnostics, non-spam retry (1 error log in 3.2 s, real IP preserved, UDP cleaned up), recovery after blocker closed, and immediate exclusive rebind of UDP+TCP after `Dispose()`
5. `[PASS]` Slow-link warning (`< 1 Gbps`) names adapter (`Ethernet 2`), description (`USB 2.0 Ethernet Adapter`), and speed (`100 Mbps`)
6. `[PASS]` Firewall diagnostics (`1` profile, `0` block rules, `allowed=True`)
7. `[PASS]` Unicast discovery reply + higher-IP 5 s fallback dial + canonical tie-break deduplication
8. `[PASS]` `.part` safety (bad checksum & mid-stream disconnect leave existing files untouched, `0` leftover `.part`)
9. `[PASS]` `AdapterScanner` wired-only check (`1` wired adapter found on this HP)
10. `[PASS]` Auto discovery + tie-break TCP connect in `283 ms` (loopback)
11. `[PASS]` 3,000 small files (loopback A→B push) verified byte-for-byte (`9.2 MB` in `9.0 s`, `1.0 MB/s`, `332 files/s`)
12. `[PASS]` 128 MB striped file + 500 small files (loopback B→A pull) verified byte-for-byte (`129.0 MB` in `1.1 s`, `113.1 MB/s`)
13. `[PASS]` Conflict modes (`Overwrite`, `Rename`, `Skip`)
14. `[PASS]` Ask-destination handshake (receiver chooses folder, sender sees chosen path)
15. `[PASS]` Raw stream wire benchmark (loopback, 512 MB, 8 streams): `1.35 GB/s` (`11,558 Mbps`)
16. `[PASS]` Small-file wire benchmark (loopback, 25,000 × 4 KB packed + XXH64): `504.9 MB/s` (`4,235 Mbps`, `129,242 files/s`)

*All throughput numbers above are **single-machine loopback** figures, not physical Ethernet cable speeds.*

---

## 5. What Could NOT Be Tested Without Two Laptops

1. **Physical HP ↔ Lenovo T490s Ethernet link:** The HP's `Intel(R) I219-V` was unplugged during testing, so real cable discovery, ARP/link-local (`169.254.x.x`) negotiation, and bidirectional TCP over the USB 2.0 Ethernet adapter could not be tested.
2. **Real Windows Firewall asymmetric blocking / BLOCK rules:** Loopback bypasses Windows Firewall, so real-world firewall drops, `Public` vs `Private` profile behavior on an "Unidentified network", and live detection of a real Boom BLOCK rule on the Lenovo could not be exercised end-to-end.
3. **Real 100 Mbps USB 2.0 Ethernet saturation:** Only the synthetic warning trigger was tested; actual sustained transfer rate (~11–12 MB/s ceiling on 100 Mbps) over the USB 2.0 adapter with independent laptop SSDs requires both machines.
4. **Interactive WPF single-instance UX & live UI dialogs:** The single-instance `Mutex`, foreground window activation, `MessageBox` popup, `SlowLinkBanner` visual layout, `Allow access` UAC prompt, and live `Browse…` / drag-and-drop flows were not interactively clicked through on a real second instance.
5. **Existing user settings reset on HP/Lenovo:** Existing `%LOCALAPPDATA%\Boom\settings.json` files on either laptop were left untouched (on this HP it currently stores `ConflictMode: 0` / `Overwrite` and `StreamCount: 16`).
