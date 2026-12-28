# Changelog

All notable changes to **hass_ids_local** are documented in this file.

## [v0.2.7]

> **Important Upgrade Notice:** This release updates **`board_compat.h`** and Home Assistant MQTT discovery payloads (adding dual availability tracking on `panel_link` and restricting `alarm_control_panel` buttons to `arm_home` and `arm_away`). Before flashing `hass_ids_local.ino`, update `board_compat.h` to the latest version, and after flashing, press **Rebuild Entities (Debug)** on the device page in Home Assistant so the updated discovery configs are applied.

### What's Changed

#### Features & Home Assistant Integration
* **Dual Availability on `panel_link`:** Updated Home Assistant MQTT discovery payloads (`mqttBuildHassPanelAvailabilityJson()`) so partition, zone, trouble, and PGM entities require both MQTT `"online"` and `"panel_link": true` (`avty_mode: "all"`), automatically marking panel entities `unavailable` if the serial link to the alarm panel is lost while keeping the `Panel Link` diagnostic sensor active.
* **Streamlined `alarm_control_panel` Modes:** Added `"sup_feat":["arm_home","arm_away"]` to `mqttBuildHassPartitionConfig()` to hide unused arm/trigger buttons in Home Assistant (use the dedicated Stay Profile buttons for profiles `1`–`4`).
* **Invalid PIN / Command NACK Rejection Reporting:** Replaced `DiscoverReportsNoneFrame` with `NegativeAckFrame` (`0x48 0x4E 0x05`) and added `ActionRejectionReason` in `fromPanelParseActionRejected()` so wrong PIN entries or denied write commands emit a distinct `"Rejected by panel (invalid PIN or command denied)"` `actionerror` event.
* **Daily Periodic Auto-Test Log Decoding (`0x24`):** Added `DailyAutoTestReport = 0x24` to `DiscoverLogEventCode` and `fromPanelParseDiscoverLog()` to format the panel's daily `00:10:00` periodic test event (`"System Auto-Test Report #<n>"`).
* **MQTT Keep-Alive Tuning:** Configured `mqttClient.setKeepAlive(22)` in `initMqttService()` to give a ~33-second LWT grace window against brief 2.4 GHz Wi-Fi hiccups.

#### Bug Fixes & Stability
* **Stale Log ACK Prevention:** Reset `currentSystemState = SystemState::Heartbeat` immediately after transmitting `toPanelSendLogAck()` so the state machine cannot re-send an extra log acknowledgment before the panel's `ActionSuccess` reply arrives.
* **Stay Profile Disarm Recovery:** Added a self-healing check in `fromPanelParseDiscoverPanelStatus()` that clears `activeStayProfile = 0` and recalculates stay-bypassed zones whenever `SN` reports a partition is disarmed (`!newArmed`), recovering cleanly if the ESP reboots mid-arm.
* **Stay Command Profile & PIN Validation:** Tightened `stay` command parsing in `systemProcessCommand()` so single-digit invalid profiles (e.g., `stay 1 5`) are rejected instead of being passed as a PIN, accepting only `1`–`4` for profiles and `4`- or `6`-digit strings for PINs.
* **Early Boot Sync Guard:** Guarded `PanelResponseType::ActionSuccess` with `if (!zonePageSyncComplete)` so handshake acknowledgments during initial sync cannot prematurely jump the state machine into `Heartbeat`.
* **Home Assistant Discovery Rebuild Reset:** Reset `mqttHassDiscoveryStep = 0` when `zonePageSyncComplete` finishes or when the `rebuild` command is triggered, preventing partial discovery publishes if `rebuild` is pressed repeatedly.
* **Retained Command Topic Cleanup:** Published an empty retained payload (`""`) to `topic_alarm_commands` upon MQTT broker connection in `mqttMaintainConnection()` so stale retained commands are never re-executed on reconnect.

#### Cross-Platform Compatibility (`board_compat.h`)
* **ESP32 Wi-Fi Hostname Ordering:** Replaced `compatSetWiFiHostname()` with `compatSetWifiHostnameAndStaMode()` in `initWiFiNetwork()` so `WiFi.setHostname()` is called *before* `WiFi.mode(WIFI_STA)` on ESP32 (preventing default `espressif` DHCP hostnames).
* **ESP32 Core `< 3.x` vs. `>= 3.x` Socket Timeout:** Added `compatSetSocketClientTimeoutMs(espClient, 1500)` in `initMqttService()` to pass seconds on ESP32 Core `< 3` and milliseconds on ESP8266 and ESP32 Core `>= 3`.

#### Documentation
* **README & Wiring Diagram:** Updated `README.md` with an example wiring diagram and documentation improvements.


## [v0.2.6]

> **Important Upgrade Notice:** This release updates the Home Assistant MQTT discovery template for partition `alarm_control_panel` entities to support `arming` (exit delay) and `pending` (entry delay). After flashing, press **Rebuild Entities (Debug)** on the device page in Home Assistant so the updated discovery config is applied.

### What's Changed

#### Features & Protocol
* **Live Exit Delay & Entry Delay States:** Decoded partition armed nibbles `0x03` (`StateExitDelay`) and `0x04` (`StateEntryDelay`) in `SN` (`DiscoverPanelStatusFrame`), publishing `exit_delay` and `entry_delay` in `alarm_status` JSON (and on `p<n>_status` sensors) while mapping them to `arming` and `pending` on Home Assistant's `alarm_control_panel` entity.
* **Entry Delay Event Log Decoding (`0x58`):** Added `PartitionEntryDelay` (`0x58`) to `DiscoverLogEventCode` and `fromPanelParseDiscoverLog()` to decode both the partition and triggering entry-delay zone (`"Partition <n> Entry Delay Started - <Zone>"`).
* **Contact ID Code `134` Support:** Added `EntryExitBurglaryZoneAlarm = 134` to `DiscoverReportEventCode` and `fromPanelParseDiscoverReport()` to format Entry/Exit zone burglary alarms (`"Partition <n> Entry/Exit Burglary <Event/Restore> on Zone <z>"`).



## [v0.2.5]

> **Important Upgrade Notice:** This release updates both **`secrets.h.example`** and **`board_compat.h`**. Before flashing `hass_ids_local.ino`, replace `board_compat.h` with the latest version and add the new `otaPassword` setting to your `secrets.h` (see `secrets.h.example`).

### What's Changed

#### Features & Configuration
* **Optional Arduino OTA Password:** Added support for `otaPassword` in `secrets.h` (`secrets.h.example`) inside `initOTAService()`, securing over-the-air updates when set while leaving OTA unauthenticated if set to `""`.
* **Wi-Fi DHCP Hostname:** Configured `initWiFiNetwork()` to register `otaName` (`HYYP_Local`) as the board's DHCP hostname via `compatSetWiFiHostname()` in `board_compat.h` before connecting.

#### Bug Fixes & Stability
* **Immediate MQTT Disconnect State:** Cleared `mqttReady = false` immediately when `!mqttClient.connected()` in `mqttMaintainConnection()`, ensuring inbound panel logs (`DL`) and reports (`DR`) stop being acknowledged the instant the broker disconnects.
* **Time Sync State Reset:** Reset `timeQuerySent = false` when starting a new `SystemState::SyncTime` cycle in `panelEngineManageTimeSync()` so a previous watchdog recovery cannot skip the time query.
* **Link Watchdog Timing Safety:** Updated `panelEnginePanelLinkWatchdog()` to read `millis()` internally instead of relying on the caller's timestamp, preventing unsigned underflow if a serial byte arrives during the same `loop()` pass.
* **Unconfigured PGM Command Guard:** Added a `!pgm.configured` check in `systemProcessCommand()` so MQTT or Telnet `pgm` commands reject unconfigured outputs before modifying state or queueing bus traffic.
* **Extended JSON Text Sanitization:** Updated `utilSanitizeJsonText()` to also replace non-ASCII / high-bit bytes (`>= 0x80`) with `_` so uninitialized EEPROM bytes cannot break MQTT JSON payloads.

#### Documentation
* **README Link Fixes:** Corrected broken links and file references in `README.md`.


---

## [v0.2.4]

### What's Changed

#### Configuration & Cleanup
* **Simplified Configuration:** Removed the redundant `mqttEnabled` flag from `secrets.h` and `secrets.example.h` to streamline setup, as MQTT is required for core integration functionality.

#### Licensing & Documentation
* **Project License Added:** Added the **PolyForm Noncommercial License 1.0.0** (`LICENSE`), source-file SPDX headers, and a `README.md` license section to clearly define permitted personal/non-commercial usage and commercial licensing terms.

---

## [v0.2.3]

### What's Changed

#### Bug Fixes & Stability
* **Event Queue Unblocking on Parse Failure:** Updated `DL` (`DiscoverLog`) and `DR` (`DiscoverReport`) handlers to log a Telnet warning and still acknowledge malformed frames when MQTT is online so a corrupted record cannot stall the panel's event queue.
* **Frame Validation & Timing:** Centralized incoming frame length/checksum validation inside `fromPanelProcessFrame()`, increased `lockTimeoutMs` from `300 ms` to `350 ms`, and guarded `toPanelSendPgmOutputCommand()` against unconfigured PGM ports.
* **Pending Action Cleanup & JSON Sanitization:** Renamed `LogCleared` / `CommandCodeLogAckSuccess` to `ActionSuccess` / `CommandCodeActionSuccess`, cleared `pendingAction` on action acknowledgment (`utilClearPendingAction()`), and sanitized `panelModelCode` for JSON output.
* **Release Build Compile Fix:** Guarded `toPanelSendRawFrame()` inside `#ifdef DEBUG_MODE` and fixed a missing semicolon in `fromPanelParseDiscoverZones()`.

#### Home Assistant & MQTT
* **Cleaner `Last Event` Entity State:** Updated `Last Event` discovery (`val_tpl`) to display the human-readable `.msg` as its primary state (avoiding Home Assistant's 255-character state limit) while keeping all metadata in attributes.
* **Standardized Event Sources:** Renamed event JSON `source` identifiers from `"DL"` / `"DR"` / `"ERR"` to lowercase `"alarmlog"`, `"alarmreport"`, and `"actionerror"`.

#### Performance & Cleanup
* **Magic Number Replacement:** Introduced system capacity constants (`MaxZones`, `MaxPartitions`, `MaxStayProfiles`, `MaxPgms`), protocol mode/action enums (`ArmMode`, `BypassAction`), and nibble decoder helpers (`utilDecodeLowNibble1Based`, `utilDecodeHighNibble1Based`).
* **Deduplication & Formatting:** Extracted `PartitionStatus::hasZones()` to eliminate repeated zone-allocation loops, enforced consistent multi-line braced `if`/`while` formatting, and removed redundant mDNS headers and unused frame constants.

---

## [v0.2.2]

### What's Changed

#### Bug Fixes & Stability
* **MQTT Discovery Wipe Fix:** Updated `mqttPublishHassDiscovery()` to return immediately after publishing an empty payload when `mqttHassWipeBeforePublish` is active, preventing duplicate publishes during entity rebuilds.
* **PGM Config Buffer Expansion:** Increased the `initPgmOutputConfigs()` scratch buffer from 256 to 512 bytes to ensure longer `userPgmOutputs` definitions parse without truncation.
* **Resync State Guard:** Added an early `return` after triggering `panelEngineDoFullResync()` inside `panelEngineHandleHeartbeat()` so the heartbeat state machine does not execute an extra polling step during a reset.
* **Time Sync Flow & Interlock Guard:** Added a `waitingForPanelResponse` check and a `timeQuerySent` guard inside `panelEngineManageTimeSync()` to prevent overlapping date/time queries and cleanly return to `Heartbeat` if a query fails.

#### Performance & Cleanup
* **Streamlined Stay Bypass Recalculation:** Removed the extra `toPanelSendDiscoverZoneStatus()` bus poll from `utilRecalculateStayBypassedZones()` when stay-bypass flags clear.
* **Telnet `raw` Command Optimization:** Passed `hexPayload` directly to `toPanelSendRawFrame()` instead of wrapping it in a temporary `String` object.
* **Dead Code & Comment Cleanup:** Removed the unused `utilLogSystemState()` helper, stripped commented-out debug blocks, and updated stale frame/command comments.

---

## [v0.2.1]

### What's Changed

#### Bug Fixes & Stability
* **Entity Rebuild Loop Fix:** Corrected the `mqttHassWipeBeforePublish` flag check at the end of Home Assistant discovery so wiping retained entities triggers a clean single resync instead of looping on normal syncs.
* **Offline Report Buffering (`DR`):** Aligned Contact ID report handling (`DR`) with event log handling (`DL`) so reports remain buffered on the panel while MQTT is offline instead of being acknowledged and dropped.
* **Timezone Init Fix:** Fixed timezone setup during initialization so the configured POSIX timezone is preserved rather than reset.
* **Zone Name JSON Sanitization:** Applied `utilSanitizeJsonText()` to zone labels parsed from the panel to prevent quotes, backslashes, or control characters from breaking MQTT JSON payloads.
* **NTP / Time Null Guards:** Added `NULL` pointer checks on `localtime()` results and ensured `utilCalculatePanelClockDriftSeconds()` returns `-1` when time data is unavailable.
* **MQTT Ready State Sync:** Updated `mqttReady` directly inside `mqttMaintainConnection()` so inbound panel frames always see the current broker connection state.
* **State Watchdog Coverage:** Simplified `panelEngineStateWatchdog()` to recover any post-startup (non-`Heartbeat`) state after 10 seconds.

#### Performance & Cleanup
* **Reduced Bus Auth Latency:** Removed the duplicate `panelEngineWaitForBusIdle()` call inside `toPanelQueueAuthChallenge()`.
* **Heap & Stack Optimization:** Eliminated the temporary `String` heap allocation in the Telnet `raw` command and refined stack buffer allocations for Telnet debugging.
* **Dead Code & Comment Cleanup:** Removed unreachable `AuthRejected` handling, shadowed heap-tracking variables, stale commented-out fields, and outdated comments for consistency.

---

## [v0.2.0]

### What's Changed

#### Improvements & Protocol
* **Instant RX Frame Dispatch:** Serial RX now processes complete frames as soon as the expected frame length and EOF marker arrive, eliminating the 5 ms silence delay (keeping the timeout as a fallback).
* **Non-Blocking SNTP Time Sync:** Replaced the blocking `NTPClient` library with the core's built-in LwIP SNTP client (`configTime`), removing an external library dependency and preventing `loop()` stalls.
* **Report Buffering When MQTT is Offline:** Panel `DR` reports are now acknowledged only while MQTT is connected, allowing the panel to buffer events during broker outages instead of dropping them.
* **Non-Interrupting Resync Logic:** Reworked the resync sequence so entity refreshes do not interrupt normal bus polling.
* **Serial Pin Init:** Removed redundant manual `pinMode` setup on the serial pins to prevent a startup `LOW` UART break before serial initialization.
* **Code Cleanup:** Replaced hardcoded Contact ID numbers with a `DiscoverReportEventCode` namespace.

#### Home Assistant & MQTT
* **Full JSON on `Last Event` Sensor:** Updated `Last Event` discovery so the entity state carries the full JSON event payload (matching its JSON attributes).
* **Rebuild Entities (Debug) Button:** Added a diagnostic button that wipes cached Home Assistant MQTT discovery configs before recreating all entities.

---

## [v0.1.0]

First public test release of **hass_ids_local** — 100% local Home Assistant integration for **IDS X-Series** alarm panels via MQTT Auto-Discovery (no HYYP module or cloud servers required).

### Highlights
* **Partitions (1–8):** Away Arm, Stay Arm (Stay Profiles 1–4), Disarm, and live alarm / exit-delay state.
* **Zones (1–64):** Live violation sensors, tamper sensors, and individual zone bypass switches (including automatic Stay Profile bypass reflection).
* **PGM Outputs (1–16):** Configurable Pulse or Latch switches in Home Assistant.
* **Diagnostics & Events:** Live panel event stream, trouble sensors (AC, Battery, Siren, Tamper), and serial `Panel Link` status.
* **Hardware Support:** Developed and tested on ESP8266; ESP32 compile path included via `board_compat.h`.

### Important Setup Notes
* **Mandatory Logic Level Converter:** Connect via a bidirectional `3.3V ↔ 5V` LLC and power the ESP from its own dedicated external supply—**never** from the panel's `5V` `VREF` pin.
* **Installer Location 196:** Set `panelSerialCode` in `secrets.h` to match the 6-digit code programmed in **Location 196** on your panel.
* **Production Mode:** `DEBUG_MODE` (Telnet diagnostics) is disabled by default for maximum stability and free heap.
