# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog], and this project adheres to
[Semantic Versioning]. Being pre-1.0, breaking changes may land in a minor
release; they will always be listed here.

Entries record whether a change was verified on real hardware, because in this
project "implemented" and "seen to work on a device" are different claims.

[Keep a Changelog]: https://keepachangelog.com/en/1.1.0/
[Semantic Versioning]: https://semver.org/spec/v2.0.0.html

## [Unreleased]

EZSP 14 support, the commands and callbacks a coordinator needs on top of
it, and `Ncp::wait_readable`.

The EZSP 14 fixes come from captures on `EmberZNet` 8.0.2 (EZSP 14, stack
version `0x8020`). Each has a regression test in
`tests/hardware_regression_ezsp14.rs` built from the captured frame, or a
byte-level test where only the layout was known. All of it has since run a
production network on `EmberZNet` 9.1.1 (EZSP 19): bringup, resume, device
joins directly and through routers, application traffic both ways and OTA
updates. "Hardware-confirmed (EZSP 19)" below refers to that network; each
entry says what has not run on hardware yet.

### Added

- `SlStatus::{EMBER_NETWORK_UP, EMBER_NETWORK_DOWN, EMBER_NOT_JOINED}` and
  `is_network_up` / `is_network_down` / `is_not_joined`, matching either
  status width.
- `leaveNetwork` (`0x0020`, options byte from EZSP 14), `setValue` (`0x00ab`),
  `clearKeyTable` (`0x00b1`), `setConcentrator` (`0x0010`) and
  `setSourceRouteDiscoveryMode` (`0x005a`), encoded as `zigbee-herdsman` does.
  **Hardware-confirmed:** `setValue` on EZSP 13, 14 and 19; `setConcentrator`
  and `setSourceRouteDiscoveryMode` on EZSP 19. `leaveNetwork` and
  `clearKeyTable` are not yet verified on hardware.
- `ConfigId::{SUPPORTED_NETWORKS, TRANSIENT_KEY_TIMEOUT_S}`,
  `Decision::MESSAGE_TAG_ONLY_IN_CALLBACK`, `ValueId::{STACK_TOKEN_WRITING,
  EXTENDED_SECURITY_BITMASK, CCA_THRESHOLD, NWK_FRAME_COUNTER,
  TRANSIENT_DEVICE_TIMEOUT}`, `ConcentratorType`, `SourceRouteDiscoveryMode`
  and `ExtendedSecurityBitmask`.
- `FrameId::name` knows every command this crate implements.
- `Ncp::wait_readable`, a cancel-safe wait for the NCP to send something.
  It only reads; the next `poll` or `command` processes what it read, so it
  can sit in a `tokio::select!` and an idle connection costs no wake-ups.
  `poll(Duration::ZERO)` processes those bytes without waiting.
  **Hardware-confirmed** on EZSP 19.
- `setRadioPower` (`0x0099`): transmit power in dBm, as a signed byte.
  **Hardware-confirmed** on EZSP 19. The "implement a command yourself"
  example in the README and crate docs now uses `setRadioChannel` instead.
- `NodeId::NULL` (`0xffff`) and `ProtocolVersion::has_send_alias`.
- `SlStatus::{BUSY, ALLOCATION_FAILED, ZIGBEE_DELIVERY_FAILED,
  ZIGBEE_MAX_MESSAGE_LIMIT_REACHED}` and the narrow `EMBER_NO_BUFFERS`,
  `EMBER_DELIVERY_FAILED`, `EMBER_MAX_MESSAGE_LIMIT_REACHED`,
  `EMBER_NETWORK_BUSY`, with `is_busy` and `is_max_message_limit_reached`
  matching either width (`zigbee-herdsman` maps `NETWORK_BUSY` to `BUSY`).
  For deciding when to retry a send. **Not yet verified on hardware.**
- `setMulticastTableEntry` (`0x0064`), so the NCP delivers a group's frames
  to an endpoint (`zigbee-herdsman` registers the Green Power group `0x0b84`
  on endpoint 242 this way). **Hardware-confirmed** on EZSP 19.
- `Callback::GpepIncomingMessage` for `gpepIncomingMessageHandler` (`0x00c5`),
  a Green Power device's frame received by the NCP's Green Power endpoint,
  with `GpAddress` (by source ID or IEEE address). From EZSP 16
  (`ProtocolVersion::GP_PACKET_INFO`, `has_gp_packet_info`) the frame ends with
  the packet information and `last_hop_lqi` is read from it; before, it is the
  GPD link byte, as in `zigbee-herdsman`. **Not yet verified on hardware**;
  the callback fuzz target covers it.

### Changed

- `NodeType` (`EmberNodeType`) for `GetNetworkParametersResponse::node_type`
  and `DeviceUpdate` (`EmberDeviceUpdate`) for the `TrustCenterJoin`
  callback's `device_update`. Breaking: both fields were `u8`. The join
  callback's doc no longer calls `0` an unsecured join: `EmberZNet` names it
  a secured rejoin.
- **Breaking:** `SendBroadcast` gains `alias` and `nwk_sequence`, and
  `SendMulticast` gains `broadcast_addr`, `alias` and `nwk_sequence`. From
  EZSP 14 both commands carry a network alias and sequence number, and
  `sendMulticast` a broadcast address in place of the non-member radius, as in
  `zigbee-herdsman`'s `ezspSendBroadcast` / `ezspSendMulticast`. Use
  `NodeId::NULL` and `0` for a send without an alias. Below EZSP 14 the new
  fields are not sent; from 14 `nonmember_radius` is not.
  `sendBroadcast` is **hardware-confirmed** on EZSP 19; `sendMulticast` is not
  yet.

### Fixed

- `SlStatus::NETWORK_UP`, `NETWORK_DOWN` and `NOT_JOINED` are `0x0015`,
  `0x0016` and `0x0017` (`sl_status.h`, `zigbee-herdsman`'s `SLStatus`); the
  `0x0b..` values were `SL_STATUS_ZIGBEE_*`. **Hardware-confirmed (EZSP 14 and
  19):** `stackStatusHandler` reports `0x0015` after `networkInit`.
- `incomingMessageHandler` on EZSP 14 decodes the `sl_zigbee_rx_packet_info_t`
  that replaced last-hop LQI / RSSI / sender / binding / address index. The
  EZSP 13 layout produced sender `0x0000` and an empty payload for every
  message. **Hardware-confirmed (EZSP 14 and 19).**
- `messageSentHandler` on EZSP 14 reads the status first, and accepts an
  absent message payload. **Hardware-confirmed (EZSP 14 and 19).**
- `exportKey` on EZSP 14 reads status, key, then the echoed context
  (`zigbee-herdsman` `ezspExportKey`); the response gains `context`. Before,
  the status and twelve key bytes were taken as the key. **Hardware-confirmed
  (EZSP 14 and 19):** the exported key matched the configured one.
- `SecurityManContext::derived_type` is two bytes (`u16`), making the context
  18 bytes as in `EmberZNet` and `zigbee-herdsman`. Breaking: the field type
  changed.
- `setManufacturerCode` accepts the status `EmberZNet` 8.0.2 sends; the
  response gains `status: Option<SlStatus>`. **Hardware-confirmed (EZSP 14 and
  19).** `clearTransientLinkKeys` accepts one likewise (not yet seen on EZSP 14).
  Breaking: both responses changed from unit structs.
- A command the NCP refuses with `invalidCommand` (`0x0058`) now fails at once
  with `EzspError::InvalidCommand { frame_id, reason }` instead of waiting out
  the timeout. **Breaking** for code matching `Classified` exhaustively: it
  gains `Classified::Rejected { reason }`, matched on the pending sequence
  alone, since the frame id is by definition not the command's. Not yet seen
  on hardware.

## [0.1.1] — 2026-09-05

No code changes. `0.1.0` recorded a source commit in its `.cargo_vcs_info.json`
that no longer exists: the repository's history was rewritten shortly after
publication to remove an email address that had leaked into commit metadata,
which changed every commit hash. A published version is immutable, so the
provenance of `0.1.0` cannot be corrected in place — this release records a
commit that is actually reachable.

`0.1.0` is left published rather than yanked. It is functionally identical and
nothing depends on it by exact version; yanking would warn every existing
lockfile for a metadata inaccuracy.

### Added

- `Ncp::stack_version`, the NCP firmware's own version number from the
  negotiation exchange. It identifies the firmware build — `0x7440` for
  EmberZNet 7.4.4 — and firmware builds are what differ between reports. It was
  previously only visible in a debug log, which meant answering "which firmware
  was that?" required reproducing the connection.
- `Ncp::poll`, which reads for callbacks without issuing a command.
- `sendUnicast` (`0x0034`), with the `messageSentHandler` confirmation.
  **Hardware-confirmed:** a `genOnOff` command opened and closed a real water
  valve, and the delivery report's destination, APS sequence and tag all match
  the send that produced it.
- Project scaffolding for outside contributions: issue and pull request
  templates, a code of conduct, a security policy, and this changelog.
- Twelve further commands, driven by a real consumer rather than by working
  through the specification: `setManufacturerCode`, `networkState`,
  `formNetwork`, `getNetworkParameters`, `sendBroadcast`, `sendMulticast`,
  `getConfigurationValue`, `setInitialSecurityState`, `clearTransientLinkKeys`,
  `getValue`, `exportKey` and `getNetworkKeyInfo`. These are what
  [`rszigbee`](https://github.com/deatherving/rszigbee) needs to run a
  coordinator, and it now uses this crate as its EZSP transport.
- `--close-join` in the `startup` example, which closes a join window and
  clears the commissioning key. Opening a window without closing it leaves the
  well-known `ZigBeeAlliance09` key valid indefinitely, which is the difference
  between a window and an unlocked door.
- `tests/extending_from_outside.rs`, which defines a command this crate does
  not implement from a *separate* crate and drives it through the runtime.
  `Command` is an ordinary public trait, so a user who needs a command nobody
  has needed yet can write it in their own crate rather than forking or waiting
  for a release — and because that test is an integration test, it can only
  reach what a real dependent can reach. If the public API ever loses a piece
  needed for this, it stops compiling.
- Usage and extensibility examples in the crate documentation and the README,
  both compiled as doctests.
- A `cargo package` job in CI, which builds the crate from only the files that
  would be published. It catches an `exclude` entry that drops something the
  build needs — invisible locally, because the file is still on disk.

### Security

- **Frame logging published key material.** Every EZSP frame is logged at debug
  level, and `CONTRIBUTING.md` asks bug reporters to attach that output. For
  four frames the payload *is* the secret: an `exportKey` response is sixteen
  bytes of network key, and `importTransientKey` and `setInitialSecurityState`
  carry keys outbound. Filing a bug report would have published the reporter's
  network key. Those frames now log their length only, decided from the pending
  command so that a response which fails to parse is redacted too — precisely
  the case whose bytes get pasted into an issue.

  Worth noting how it survived: the key types redact in `Debug` and always did,
  so every test of that passed. The leak was one layer below, in the raw bytes,
  before anything had been decoded into a type that could redact itself.

### Fixed

- **`incomingMessageHandler` decoded its payload from the wrong offset.** Seven
  bytes of radio metadata sit between the APS header and the application
  payload — LQI, RSSI, the sender's short address, a binding index, an address
  index and a length prefix — and all seven were being prepended to the ZCL
  message. Nothing failed: the frame parsed, the payload was non-empty, and its
  first byte was a plausible ZCL frame control value.
- **`messageSentHandler` decoded every field from the wrong offset.** It
  started eleven bytes early, reading the message type as the tag and the low
  byte of the destination address as the status. With a destination of `0x3a41`
  a delivered message was reported as failure status `0x41`.
- Payloads are now taken through their length prefix rather than as the rest of
  the frame, which also drops the source-route-overhead byte some firmware
  appends instead of folding it into the application message.
- A callback arriving with no command outstanding is parsed with the extended
  header rather than whatever format the previous command used.
- A broken documentation link to zigbee-herdsman in the crate root.

### Notes

Both decoder bugs had passing unit tests. The tests asserted against bytes
assembled from the same wrong belief as the decoder, so they confirmed the bug
rather than catching it. Only a real device found them. The captures are now in
`tests/hardware_regression.rs`, and the replacement unit tests assert on
offsets.

## [0.1.0] — unreleased

Initial implementation. Not yet published to crates.io.

- ASH: framing, byte stuffing, CRC-16/CCITT, data randomisation, ACK, NAK,
  retransmission with a bounded window, the reset handshake, duplicate
  suppression, sequence rollover, and recovery after a corrupt frame.
- EZSP: both header formats, version-aware field widths, response and callback
  correlation, and nine commands.
- EZSP versions 13 through 19.
- Four fuzz targets, built and smoke-run in CI.
- Hardware-confirmed on a Sonoff ZBDongle-E (EFR32MG21), EmberZNet 7.4.4,
  EZSP 13: coordinator bringup, a real device joining, and commissioning.

[Unreleased]: https://github.com/deatherving/rsezsp/compare/main...HEAD
[0.1.0]: https://github.com/deatherving/rsezsp/releases/tag/v0.1.0
