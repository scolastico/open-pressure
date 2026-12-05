# Protocol reference

This reference describes the independently implemented blood pressure paths. It separates facts recovered by static inspection from captured behavior. The [compatibility guide](compatibility.md) records what has actually been tested. The OpenPressure app includes, links and loads no original executable code, Omron SDK or proprietary native binary. The separate, test-only [Omron sandbox](omron-sandbox.md) can execute a developer-supplied native library locally.

## Source artifacts and traceability

The original supplied [decompilation notes](reference/README.md) remain verbatim. Subsequent inspection used `com.omronhealthcare.omronconnect-2026091010_arm64-v8a.xapk`:

| Artifact | SHA-256 |
| --- | --- |
| Contained `base.apk` | `ce6550f7f9ecb52d488ced25fd421a6390ed5a239761784dc5f7510f088bab9d` |
| Statically inspected `libnativeOmsec.so` | `a81351f72021fc93de7fbba526d4e3bd559a00887907f2967218015ca7f38965` |

Research used JADX class/source inspection, REA Android class inventory and LLVM ARM64 disassembly. Original-app execution was not used for those findings. Function addresses below are virtual addresses in the inspected artifact, not runtime addresses. The native inspection covers the listed STP routines, not every function in the library. Physical results came separately from user reports and supplied diagnostic exports, which are not distributed here.

## Protocol selection

A vendor UUID alone is insufficient to choose STP. WLP also uses `FE4A` / `ecbe3980-c9a2-11e1-b1bd-0002a5d5c51b` and control characteristic `b305b680-aee7-11e1-a730-0002a5d5c51b`. Discovery checks complete service/characteristic layouts. Known WLP data-bank layouts cannot trigger a speculative STP handshake. Where a complete standard BP/Optional Service path exists it can be used without speculative vendor writes.

X7 memory access additionally requires DIS model `180A / 2A24` to equal `HEM-7380T1`, `HEM-7380T1-EOSL`, `HEM-7380T1-EBK` or `X7 Smart AFib`, or exactly one of the [HEM-7196T1](#hem-7196t1) identities `HEM-7196T1-FLE` or `HEM-7196T1-FLEO`, or their firmware name `M4 Connect AFib` / `X4 Connect AFib`, or one of the five [additional single-channel catalog identities](#additional-bluetooth-catalog-maps), plus the expected WLP channels. `X7Model` maps each accepted identity to its read map. Substrings and a selected UI model do not authorize it. Marketing names are what these firmwares report on `180A / 2A24`: the tested EOSL cuff reports `X7 Smart AFib`, and a real HEM-7196T1-FLEO reports `X4 Connect AFib` (observed 2026-12-05). EBK is accepted because its original model assets match EOSL ([X7 model map](#x7-model-map-and-records)). Aliases are not evidence that other physical variants were tested. Profile registration is confirmed on the EOSL identity and its reported marketing name and on HEM-7196T1-FLE/FLEO including their firmware names; on HEM-7380T1-EBK it is untested and runs only under the developer override ([safety](safety.md#x7-profile-registration)). Other supported vendor maps require their own strict DIS identity and channel verification, as described below; unknown maps remain rejected.

`OHQBleDevice.m()` selects WLP4COM when the model's `ohqMtuSize` is 16, the library default. Otherwise it selects WLP1COM_PAIR when manufacturer type is 8/9 or a saved application LTK exists, and plain WLP1COM in all other cases. Android `getManufacturerSpecificData(0x020e)` strips the company prefix: type is payload byte 0, corresponding to raw byte 2. `OHQBleManager.c()` recognizes plain types 1/2/3/6 and encrypted types 8/9; their layouts are listed under [automatic-transfer evidence](#automatic-transfer-source-evidence). Missing or unknown data cannot select a new security mode. A saved LTK selects encryption even if the current advertisement reports a plain type. The tested cuff advertised type 6, plain WLP. A saved monitor lacking sufficient metadata is scanned by exact address before resuming.

## Standard blood pressure paths

SIG BP uses `1810 / 2A35`; parser support includes SFLOAT special values, kPa, optional timestamps/pulse/user/status and truncated-field rejection. Missing fields are not fabricated.

The inspected original APK establishes an additional BP-capable history path:

| Original source | Observation |
| --- | --- |
| `jp.co.ohq.ble.OHQUUIDDefines.Service` | Optional Service `5df5e817-a945-4f81-89c0-3d4e9759c07c` |
| `OHQDevice.NotificationEnablingState` | Subscribes BP Measurement, UDS control and Optional Service RACP as enabled |
| `OHQDevice.MeasurementRecordAccessControllingState` | Counts, then reports stored records through Optional Service `2A52` |
| `OHQDevice.NotificationEnabledState` / `BloodPressureMeasurement` | Parses BP from `2A35` |
| `RecordAccessControlPoint` | `04 01` count-all; `01 01` report-all; operator `03`, filter `01`, uint16 LE sequence for sequence filters |
| `RecordAccessControlPoint` | Vendor latest-sequence request `10 00`; response `11 00 lo hi`. This source observation is not an unrestricted outgoing-command allowance. |

The separate `GlucoseCustomCommandResponseAnalyzer` expects a 15-byte glucose-shaped payload: flags, sequence, timestamp, offset, one SFLOAT and type/location nibbles. That does not establish systolic/diastolic/pulse fields. GLS_EX `504A/504B` is therefore not decoded as BP.

`jp.co.ohq.ble.entity.internal.UserControlPoint` and `OHQDevice.UserAuthenticatingState` establish consent `02 user codeLo codeHi`, selected-user registration `40 user codeLo codeHi`, and response `20 requestOpcode result`, with `01` success. The recovered default consent code is decimal 526 (`020E`). Matching successful acknowledgment is required; Android bonding is distinct from user registration.

Dedicated time characteristics are Omron `5045 / 2A08` (seven-byte Date Time: uint16 LE year, month/day/hour/minute/second) and SIG `1805 / 2A2B` (the same seven bytes, ISO weekday, fractions256 and adjustment reason). GATT write acknowledgment alone does not verify clock read-back. X7 and vendor-memory clocks change only through registration (X7) and the explicit [clock-block sync](#clock-block-sync), never through these characteristics.

## Additional Bluetooth catalog maps

The [Bluetooth coverage guide](bluetooth-coverage.md) records the REA evidence, exact catalog identities, capacities and fixture findings for twelve further identities. Seven use the legacy four-channel reader: HEM-7151T-Z (one 80-slot bank), HEM-7340T-Z/-CA and HEM-7341T-Z (two 60-slot banks), HEM-7343T-Z (two 100-slot banks), HEM-6161T-E (one 30-slot bank) and HEM-6232T-D (two 100-slot banks). Each is a separate `VendorMemoryModel` entry; none resolves to an older model's write-aspect identity. Record widths are 16 bytes on the upper-arm models and 14 swapped bytes on HEM-6161T-E/HEM-6232T-D. All check the additive record checksum, mask the year to six bits, and use the documented index window before populated-slot reads. Their Pair/Connect key order and recoverable candidate storage follow the existing legacy path; regional suffixes remain part of the encrypted local key identity.

The source's measurement conversion suppresses movement when irregular pulse is set on the five added upper-arm identities and HEM-6232T-D. HEM-6161T-E has no movement measurement field. These rules apply only to those exact entries; the older HEM-6232T decoder retains its separately documented bit interpretation. No added legacy map reports AFib.

The single-channel `X7Model` data now also describes HEM-7143T1-E/-D, HEM-7143T2-E and HEM-7188T1-LE/-LEO. It carries each map's settings start, record width, user count and flag/year rules rather than borrowing X7 constants. The HEM-7143 maps read 68 unswapped settings/index bytes at `0x260`, followed by one 30-slot bank of unswapped 14-byte records at `0x2E8`. Their year is six bits and checksum byte 12 sums bytes 0–11. The HEM-7188 maps read 68 bytes at `0x10`, followed by one 30-slot bank of 16-byte records at `0x1C4`, with a full-byte year and byte-14 checksum. Neither family has an AFib field; the clock-word bit used for AFib on X7 never creates an AFib value here.

Single-user indexes ignore absent-user fields and never expose a second bank. A saved user-2-only import preference falls back to the available user 1; the UI offers no bank selector. Reads at these new single-channel identities are checked against their settings image or sole bank at the real GATT boundary and before encryption. Unlike the older X7 diagnostic path, arbitrary dump reads are unavailable. Plain Pair ends ready for reads without profile registration; an encrypted Pair authenticates the application and permits a subsequent manual import, never profile registration. Existing Android bonding, acknowledgment, MTU, cancellation and connection-generation guards remain in use. Encryption on HEM-7143 has no fixture confirmation and is refused at the existing MTU gate when the peer negotiates the plain fixture's ATT MTU 67.

All memory-write aspects remain blocked on these twelve identities, including under developer overrides. Imports never copy the official app's post-transfer clock/birthday/unsent-count writes. Legacy explicit Pair still provisions its application key under the existing live permit. These are source-derived implementations with synthetic protocol/service/sandbox checks; no new physical monitor has been validated.

## Other vendor-memory monitors

The [model comparison](omblepy-comparison.md) records the pinned source, bank starts, record widths and accepted model identities. `VendorMemoryModel` contains independently implemented read maps and decoders. `VendorWlpSession` performs one bounded read transaction over an ordered list of ranges, each wholly inside the model's settings window or one history bank; further ranges can be appended before END. `VendorMemoryIndex` parses the settings/index image that selects those ranges. The standard BP/Optional Service path retains discovery priority when complete; this memory path handles verified WLP layouts.

Discovery also accepts the `BLEsmart_…` name prefix without regard to letter case, including `BLESmart_…`. This is only a discovery hint: it cannot authorize a memory map or bypass the Device Information model check. The base HEM-7156T uses the same read layout and legacy transport as HEM-7155T, but is imported as a one-user model; the second bank of the pinned map is read only by Read all ([index-driven history](#index-driven-history)). Regional identities with conflicting maps remain blocked.

Legacy models use service `ecbe3980…`, four indexed RX/TX channels, and control `b305b680…`. RX channels concatenate in characteristic-index order, independently of arrival order. A 24-byte reply normally spans channels 0 and 1. The final channel may contain padding after the declared frame, but missing bytes are never fabricated. Single-channel HEM-7377T1 uses FE4A, OS bonding and no legacy application key. Its 24-byte START response requires negotiated ATT MTU ≥27.

Setup subscribes the first RX channel to allow the peripheral's security request, waits for Android bonding, then subscribes the remaining channels. For legacy models, explicit Pair sends `02` plus sixteen zeros and expects `82`, then sends `00` plus a random sixteen-byte key and expects `80`. It then unlocks with `01` plus that key and expects `81` before enabling history. Connect sends only `01` plus a saved key and expects `81`. Each acknowledgment must start with the expected `8x` byte, with a `00` status byte when present; further bytes are ignored, so a one-byte or padded acknowledgment is accepted. The active state-machine permit authorizes only its current issued frame at the actual GATT boundary.

The original app sends the same control frames through its WLP4COM graph. The enabled legacy configurations declare WLS3.0 without an `ohq_parameter` section, so `OHQBleDevice.m()` selects WLP4COM from the default `ohqMtuSize` of 16. `OHQBleDevice` then orders `CONFIRMING_ENCRYPTION` (`ohq.a.d4`: `02` plus sixteen zeros) and branches on pairing mode to `REGISTERING_USER` (`e4`: `00` plus key) or `AUTHENTICATING_USER` (`g4`: `01` plus key), all on `b305b680…`. The original fills the key from `UtilityKt.b()`, an account-email-derived value; OpenPressure uses a random key. Two differences remain. The original sends `02` on every connection and does not follow registration with `01`; OpenPressure follows the pinned omblepy order instead. The original guards `c6`, `a2` and `b6` compare only response byte 0 (`80`, `81`, `82`). OpenPressure follows that and additionally rejects a non-zero second byte. Acceptance of one-byte or padded acknowledgments is covered only by synthetic tests and still needs hardware confirmation.

The [Omron reference sandbox](omron-sandbox.md) replays synthetic HEM-7156T fixtures through Omron Connect 2026.09.03's own communication library. It reproduces the `02` confirmation on every connection and the missing `01` after registration. Unlike OpenPressure's 68-byte index read and populated-slot reads (below), the original then reads the index block at `0x10` (44 bytes) and setting-information block 3 at `0x3C` and reads only the records its index marks as unsent. It rejects a record whose sequence number at offset 10 does not match the index. After the transfer it writes the monitor's memory: the index prefix at `0x54` with the unsent counter cleared, the user's birthday block when it differs from the app profile, and block 3 at `0x80` with the phone clock plus one second and an additive checksum (`OHQWlCommand.k()` frames `len 01 C0 addrHi addrLo count data… 00 XOR`). It then ends with the same `08 0F 00 00 00 00 00 07` as OpenPressure; `08 0F FF FF FF 00 00 F8` is its error variant, sent when a session is cancelled. On Connect, the start frame, record read and decoded values agree with OpenPressure. With the app's pairing flags `0x1210`, the synthetic HEM-7156T Pair session returns settings without reading history; OpenPressure imports history during Pair. OpenPressure writes nothing to these monitors' memory during Pair or an import; its only memory write is the explicit [clock-block sync](#clock-block-sync). These are source-derived sandbox observations with synthetic data; they do not establish how a physical HEM-7156T answers.

The same sandbox replays fixtures for HEM-7150T, HEM-7155T, HEM-7342T, HEM-7361T, HEM-7530T, HEM-7600T and HEM-6232T; Omron's code decodes the same values as OpenPressure's maps for all of them. It also shows the integrity checks Omron's code applies; OpenPressure now applies the ones described under [record and index validation](#record-and-index-validation). Omron additionally reads only records its index marks as unsent and checks each record's sequence number against the index; OpenPressure reads every populated slot and does not. On 14-byte maps the index uses the same swapped byte pairs as the records. See the [model findings](omron-sandbox.md#other-legacy-vendor-memory-models).

Keys are scoped by monitor address and verified model and encrypted with Android Keystore. A pending key is saved durably before provisioning; retrying Pair reuses it until acknowledgment. Successful acknowledgment promotes it without prematurely destroying the prior saved key. Connect may try the pending and prior key after a negative unlock response (`81` followed by a non-zero byte, with any padding), but cannot switch to programming. Key bodies and notifications are omitted from diagnostics; disconnect revokes the permit and clears in-memory candidates.

History uses exact START `08 00 00 00 00 10 00 18`, addressed READs wholly within the model's settings window or one mapped bank, and END `08 0F 00 00 00 00 00 07`. A four-channel legacy reply carries at most 64 bytes, 8 of framing and 56 of data, so READs request 1–56 bytes there; single-channel HEM-7377T1 requests at most 16. Record reads use the largest whole number of records that fits: 48 bytes (three records) on 16-byte maps, 56 bytes (four records) on 14-byte maps and 16 bytes on HEM-7377T1. The index image is read in a 56-byte block plus the 12-byte remainder. The outgoing command policy enforces the same per-model limit. START requires a sixteen-byte identity payload; READ requires its exact access/address/count echo, declared size, zero status and valid XOR. A malformed response fails the session; timeout/disconnect retains previously decoded records. Erased all-`FF` slots are skipped, and unread counters are never reset. All addressed EEPROM writes and firmware commands remain blocked for these added models, except the single planned frame of an explicit [clock-block sync](#clock-block-sync). In the sandbox, Omron's code also issues reads above 16 bytes on these models (44 bytes for the index); no physical monitor has answered a read above 16 bytes from OpenPressure yet.

### Index-driven history

Index support is limited to maps whose index prefix is evidenced: HEM-7150T, HEM-7155T, HEM-7156T, HEM-7342T, HEM-7361T, HEM-7530T, HEM-6232T and the seven additional legacy [catalog identities](#additional-bluetooth-catalog-maps). HEM-7322T and HEM-7377T1 have no evidenced index prefix, and HEM-7600T records carry no sequence number. HEM-7322T and HEM-7600T therefore always read every slot of the selected banks, and HEM-7377T1 always reads every slot of both shared banks.

On an index-supported model, Import, Pair and automatic imports first read the 68-byte settings/index image at `0x10` (16-byte maps) or `0x260` (HEM-7530T, HEM-6232T, HEM-6161T-E, HEM-6232T-D). On 14-byte maps the image is un-swapped pair by pair, like the records. Its logical prefix is little-endian, per user *u* (1 or 2):

| Field | Logical offset | Use |
| --- | --- | --- |
| Position | u16 at `2·(u−1)` | Low byte: next write position; bit 14: bank full; other bits ignored |
| Unsent count | u16 at `4+2·(u−1)`, low 15 bits | Informational; never reset |
| Sequence | u32 at `8+4·(u−1)` | Record sequence counter; informational |

A user's index is trusted when the next write position is at most the bank capacity. With the full flag (bit 14, the same flag as in the X7 pointer layout) every slot of the bank is populated; otherwise slots 0 to position−1 are. The sequence counter does not decide the populated count. This matches what Omron Connect 2026.09.03's code does with synthetic indexes in the [sandbox](omron-sandbox.md#other-legacy-vendor-memory-models), including the `hem-7155t/connect-wrapped-index` fixture; how a physical monitor sets the flag has not been observed. The app appends slots 0 to count−1 of each selected bank as ranges in the same session; an empty bank adds no reads. If any selected user's index is untrusted, the HEM-7530T block-3 checksum fails, or the index read itself fails (no reply within 15 seconds, or a framed, checksummed reply with a non-zero status), the import falls back to every slot of the selected banks in the same session; it never aborts for index reasons. A failure while reading those banks still fails the import. Either way the session then sends one END without writing. Unread counters and the monitor's memory are never written.

The selection follows the saved **Readings to import** setting (value 1 = user 1, 2 = user 2, 3 = both; default both). A user whose bank the model does not offer is ignored, and a selection left without any offered user means user 1. HEM-7377T1 always reads both banks because they are shared; readings are kept by the user marker in each record. HEM-7156T is treated as a one-user model, as in Omron's configuration: index-driven imports read only bank 1. **Read all** skips the index and reads every slot of the selected banks; on HEM-7156T it then reads the second bank of the pinned omblepy map (`0x458`), which Omron's configuration lacks. When that bank's read goes unanswered for 15 seconds or returns a framed, checksummed reply with a non-zero status, the app keeps the bytes already validated, drops the remaining ranges and proceeds to END without failing. The same reply on any other bank still fails the session. Read all is manual only; automatic imports never use it.

### Record and index validation

On models whose maps the [Omron sandbox](omron-sandbox.md) replayed (HEM-7150T, HEM-7155T, HEM-7156T, HEM-7342T, HEM-7361T, HEM-7530T, HEM-7600T, HEM-6232T), a non-erased record must carry an 8-bit additive checksum: logical byte 14 of a 16-byte record, or byte 12 of a 14-byte record after un-swapping, equals the sum of the bytes before it. A mismatch counts as a rejected slot; other readings remain saved, but an index-driven or fallback import is incomplete. A read of every slot (Read all, or a model without index support) that reaches an acknowledged END is reported complete with the number of unreadable slots; it still does not checkpoint an automatic import. HEM-7322T and HEM-7377T1, which no fixture covers, keep field checks only. On HEM-7530T, logical index bytes 44–57 (setting-information block 3) must sum to byte 58; a mismatch makes the index untrusted. On HEM-7600T, byte 14 of the sixteen-byte START identity must equal the sum of bytes 0–13, otherwise the session is refused.

These rules come from source inspection and are covered by synthetic tests. In the sandbox, Omron's own code detects the same corrupted record and index bytes in the negative fixtures; Omron then stops, while OpenPressure keeps the other readings or falls back to a full read. That shows agreement with Omron's software, not physical behavior. How real monitors fill the index, whether they answer 56-byte reads, and how a HEM-7156T without a second bank responds have not been observed on hardware.

Pair proceeds directly from successful key setup to history on the same GATT connection. Connect leaves history available for an explicit Import, or for an explicit [clock-block sync](#clock-block-sync) in place of it. An [automatic import](automatic-import.md) uses Connect's saved-key unlock and starts history immediately. After reading all selected ranges, the app issues its single END and writes nothing. Earlier versions attempted a best-effort SIG Current Time or Omron Date Time write before END on these monitors; that step was removed, and standard-profile monitors keep their explicit time control. An acknowledged END establishes session completion. If the link drops during finalization after all history has been read, the app reports the imported readings while explicitly stating that END was not acknowledged.

## X7 WLP transport

Required FE4A channels:

| Role | UUID |
| --- | --- |
| TX | `db5b55e0-aee7-11e1-965e-0002a5d5c51b` |
| RX | `49123040-aee8-11e1-a74d-0002a5d5c51b` |
| SYS | `b305b680-aee7-11e1-a730-0002a5d5c51b` |

Plain WLP enables RX notifications, then SYS notifications, waits 500 ms and sends exactly 20 SYS bytes: `11 nonce[4] zero[15]`. The nonce is fresh random data for each transaction. The response must begin `91 00 nonce[4] 00`, with at least seven bytes. Status, nonce echo and final flag are checked. Reserved trailing padding is ignored: the tested cuff returned a valid 244-byte padded response. Unrelated messages cannot establish readiness. Disconnect clears readiness and connection-generation guards prevent stale callbacks from continuing setup.

Evidence: `OHQBleDevice.q()` orders RX, SYS, `WAIT_WAKEUP`, transaction and `CONNECTED`; `ohq.a.q4` uses `ohqWaitWakeupDeviceTime`, default 500 ms; `r3` builds `OHQSysCommand.e()`, and `r5` checks the response. `ohq.a.m2` calls `BLEDevice.J(..., 1, ...)`; `BLEDevice.I/J -> L` maps argument 1 to Android `WRITE_TYPE_NO_RESPONSE`. The nonce request and single-channel data use that mode, and characteristic properties must allow it. Cryptographic handshakes and later queued SYS commands use acknowledged writes.

The read-only outgoing WLP frames are:

```text
START  08 00 00 00 00 10 00 18
READ   08 01 00 addressHi addressLo length 00 XOR
END    08 0F 00 00 00 00 00 07
```

Read count is 1–16; access/high-address byte must be zero, and a request cannot cross `0x10000`. XOR covers the frame. `OHQWlCommand.j(true)` / `g(true)` establish START/END. Its `e()` checks response opcode and echoed access/address/count bytes 2–5; `s()` reads status at the second-last byte, and `p()` extracts bytes 6 through length−3. The implementation requires the correct XOR, zero status and exact payload length, with bounded fragment reassembly. Read blocks use 16 bytes when MTU permits the 24-byte reply, otherwise 8. Missing bytes are never synthesized.

The captured successful END response is `08 8F 00 00 00 00 00 87`. Every requested byte plus this final acknowledgment is required for a complete read. The original model has `keep_connection_support=false` and a 3000 ms connection-cancel delay; the tested cuff shut down about 3.2 seconds after END with Android GATT 257. Completed results survive this expected closure. A partial read or merely sending END does not qualify. A fresh transfer requires waking/reconnecting.

Plain Pair intentionally refreshes Android bonding. Static source sequence: `OmronCommLibManager` chooses `OGSCConnectionMode.REGISTRATION`; `ogsc.a.t2` / `OGSCWLConnectMode.a(1)` select lower mode 0; `ohq.e.a()` passes it to `BLEDevice.o()`; `ble.a.o0.a()` saves it and resets retry counter H. `BRANCH_REMOVE_BOND` guard `ble.a.l1.a()` takes removal for mode 0, H=0 even when the ordinary removal flag is false. `ble.a.b1` / `ble.a.o2.t()` remove the bond before new bonding. OpenPressure waits for the new state sequence; stale BONDED broadcasts cannot complete the new attempt. Connect reuses a bond. Android may block hidden-API removal, requiring the user to forget the cuff in system settings.

## X7 model map and records

In the inspected APK, `res/raw/device_category.zip` contains `device_category/0x0000/HEM-7380T1-EOSL/DeviceConfig.sys`, `VitalDataIndexes.json` and `OtherInfo.json`. These supply the independent record map. The `HEM-7380T1-EBK` directory has identical JSON files and a `DeviceConfig.sys` that differs only in its `model_id` line. Other WLD3.0 models in the same archive, such as HEM-7376T1 and HEM-7381T1 through HEM-7388T1, have their own configurations and are not accepted on the X7 path. `OtherInfo.json` specifies byte order 1 and `ignoreCheckSumBlocks` 1/2, which names setting-information blocks 1 and 2 of the index image (block 3 carries a checked sum), not records; `ogsc.a.h0.h()` establishes little endian and bit numbering from the least significant bit. `com.omronhealthcare.connectivitylibrary.mappers.DataMapperKt.e()` identifies movement, irregular pulse and the separate AFib field.

| Region | Logical address and bounds |
| --- | --- |
| Settings/index | `[0x0010, 0x0054)`, 68 bytes |
| User 1 BP bank | `0x01C4`, 100 slots × 16 bytes; end `0x0804` |
| User 2 BP bank | `0x0804`, 100 slots × 16 bytes; end `0x0E44` |
| Separate PPW area | Starts `0x010000`, outside exposed 16-bit reads |

`h0.c/w` interprets pointer/full masks; `o6` applies latest-position correction −1. For BP pattern `OF00000011111111`, full is bit 14 and the low byte is the next pointer. With full clear, next pointer is the populated-slot count; with full set all 100 slots are eligible. Invalid pointers fail. A fresh index and its block-3 additive checksum are checked before history reads. `o6.e()` constructs valid slot ranges rather than sweeping holes. `WlpReadSession.appendRange()` extends a completed range before END in the same session, with bounded per-range and aggregate length. Zero-record banks generate no data requests, and only the banks chosen under **Readings to import** are read (default both).

| Field | Position in 16-byte record |
| --- | --- |
| Systolic / diastolic / pulse | byte 0 + 25 / byte 1 / byte 2 |
| Year | full byte 3 + 2000 |
| Hour / day / month | LE word at 4: bits 0–4 / 5–9 / 10–13 |
| Irregular pulse / movement | word at 4: bits 14 / 15 |
| Seconds / minutes | LE word at 6: bits 0–5 / 6–11 |
| Cuff / AFib flags | word at 6: bits 12 / 13 |
| Consecutive measurement | word at 6: bits 14–15 |
| Other metadata | byte 8; byte 9 low/high nibbles include artifact/IHB fields |
| Sequence | LE uint16 at bytes 10–11 |
| Record checksum | byte 14: 8-bit sum of bytes 0–13; byte 15 reserved |

Movement, irregular pulse and AFib are decoded for display (on the [HEM-7196T1](#hem-7196t1) the first two read as clear when AFib is set); unimplemented metadata remains in the raw record. No mean arterial pressure is invented. A non-erased record whose byte 14 is not the 8-bit sum of bytes 0–13 is rejected on every X7-family identity (HEM-7380T1-EOSL/EBK, a bare HEM-7380T1 and HEM-7196T1-FLE/FLEO), as Omron Connect 2026.09.03's code does in the [sandbox](omron-sandbox.md#hem-7380t1-x7-findings) (`hem-7196t1/connect-bad-record-checksum`); the slot counts as rejected and the other readings are kept. Physical X7 records have not yet been checked against this rule; see [hardware validation](hardware-validation.md). An all-FF or invalid slot inside a declared populated range makes the transfer incomplete. Malformed measurements are reported as rejected; invalid dates, including seconds 60–63, remain unavailable. Circular physical slot order is not chronology; records are sorted using valid timestamps while retaining raw sequences and user-bank identity.

The tested cuff returned E3 for address zero and for a read crossing a predicted populated error-log boundary. E3 remains an opaque device error, not a proven universal “unpopulated” or “authentication failed” code. Recovered error-region examples are user 1 `[0x0098,0x00B6)` (3 × 10 bytes), user 2 `[0x00FC,0x0106)` and hardware `[0x0160,0x016A)` in the captured index. These are index-dependent observations, not blanket permission to sweep those ranges. They are not used for ordinary BP history. Unknown addresses are not automatically probed.

### HEM-7196T1

Experimental and hardware-untested. Omron Connect 2026.09.03's catalog lists HEM-7196T1-FLE as "M4 Connect AFib" (category 0, group `0x00EB`) and HEM-7196T1-FLEO as "X4 Connect AFib" (group `0x00E1`); both `device_category` folders are byte-identical apart from `model_id`. Their `DeviceConfig.sys` equals HEM-7380T1-EOSL's except `connect_type=WLD4.0` (a value no class of Omron's library reads), 60 records per user and user 2's bank at `0x584` (`0x1C4` + 60 × 16). The settings/index image at `0x10` (68 bytes), the pointer layout, the 16-byte record layout, block 3 and its staging address `0x80`, the `0x54` prefix, frame lengths, `ohqMtuSize=244` and the setting read/write indexes are the same, so Omron selects the same single-channel WLP route, plain or encrypted from the advertisement type 8/9 or a saved key. OpenPressure reads user 1 at `[0x01C4,0x0584)` and user 2 at `[0x0584,0x0944)`; a pointer above 60 is invalid. The only record-decoding difference in `VitalDataIndexes.json` is that irregular pulse (`0006`) and movement (`0007`) are forced to 0 when the AFib bit (word at 6, bit 13) is set; OpenPressure applies this rule to these identities only.

The catalog names are display names only, never accepted identities: M4 / X4 names also cover other generations. No HEM-7196T1 Device Information string has been observed; a device report from a real cuff will show what the firmware reports, and any other string, such as the catalog names, stays rejected.

Public captures by peisenh and userx14 in omblepy issue 68 show a HEM-7196T1-FLE that exposes its GATT services only after an Android bond and that used the encrypted route: the SYS `11` nonce transaction, `70 05` / `F0 85` (whose reserved 16 bytes carried the cuff's Bluetooth address) and `70 06` / `F0 86`, then `C0`-framed encrypted frames on SYS, TX and RX. The streaming characteristic `8858eb40-aee8-11e1-bb67-0002a5d5c51b` is not used by transfers and OpenPressure never writes it. OpenPressure's own run against such a cuff has not happened.

Because marketed M4 / X4 names cover other generations, the Device Information identity alone selects the map, and an advertisement that names another X7-family catalog model (`0x00D4` HEM-7380T1-EOSL, `0x00D3` HEM-7380T1-EBK, `0x00EB` and `0x00E1` above) in its `BLEsmart_<category><model>` name or type 8/9 payload ends the session before any write. An advertisement without such an ID never contradicts.

In the app the history ranges built from the index are checked against the verified model's banks before each read is appended. The GATT boundary's X7 read rule still allows any 1–16-byte read below `0x10000` because the manual **Read memory** tool depends on it; binding that rule to the model's banks is a possible follow-up.

## X7 encrypted WLP and authorization

The encrypted path orders SYS then RX subscriptions, nonce verification, application encryption and cuff authorization. `ohq.e.a()` disables explicit Android `createBond()` for custom pairing; `ohq.a.s4` chooses fresh keys for Pair and the stored key for Connect. `ohq.a.s6/t6/u6` send `70 01` (89 bytes), `70 05` and `70 06` (46 bytes) using acknowledged writes. The independent `SecureSession` implements the native format below and wraps the completed LTK using Android Keystore.

After encryption, `ogsc.a.b3` / `OHQSysCommand.c()` send the exact 20-byte authorization poll `20 01 00` plus 17 zero bytes. `ogsc.a.b6` limits it to WLP1COM_PAIR. `OHQSysCommand.j()` checks response result byte 2, and `ogsc.a.e3/c6` interpret `A0 01 00 state`: `00` waiting, `01` complete, `02` rejected. Waiting polls have a total 60-second bound. Unknown states, bad results and truncated replies fail closed. Only explicit COMPLETE plus SYS verification enables reads; a physical-button-specific notification was not established.

Some cuffs (a captured HEM-7196T1-FLE) need an Android bond before they allow GATT access. When a descriptor write, characteristic write or read on the encrypted route fails with insufficient authentication or encryption (ATT status 5 or 15) while the monitor is not bonded, the operation stays queued until Android reports the bond, then runs exactly once more. OpenPressure never calls `createBond()` here, in line with Omron's library; a second failure, a cancelled bond, a bonded monitor or 60 seconds without a bond end the session. Before the model is known the same wait covers only the Device Information model read, and only when an encrypted advertisement (type 8/9) or a saved application key already selects the encrypted route. Once the application session is established nothing is held, because a retry would encrypt the frame again under the next counter; such a failure ends the session. A `BOND_NONE` broadcast ends the wait only after `BOND_BONDING`. This wait is hardware-unvalidated. Whether OpenPressure can reach a cuff that hides its services until it is bonded is unknown: the wait starts only once the services were discovered and either the Device Information read (with an encrypted advertisement or a saved key) or a later step of the encrypted route was refused for link security.

Every post-handshake vendor command is checked in plaintext before encryption, then authenticated incoming frames pass integrity, counter and replay checks before parsing. There is no generic encrypted-write escape from the command policy. Disconnect/error revokes readiness. Pairing bodies, challenges and keys are omitted from diagnostics. This path has software tests but no captured hardware interoperability confirmation. The [Omron reference sandbox](omron-sandbox.md#encrypted-x7-route-findings) runs fresh pairing, saved-key authentication, the authorization poll and encrypted transfers through Omron Connect 2026.09.03's native Omsec library and through `SecureSession` against the same synthetic cuff-side peer; both interoperate with it, which is still no hardware confirmation.

The WLP4COM key frames belong to the [legacy four-channel models](#other-vendor-memory-monitors) and are blocked for X7 profiles; they are not part of X7 registration. SYS `30/34/31` configures phone notifications rather than the X7 user-selection stage and also remains blocked. Despite its name, inspected `getDeviceDetailsWithKey` through `m4/n4/q3/o4` reads requested Device Information values; its list contains information keys, not proof of a shared device secret.

## Clock-block sync

**Sync clock** writes the monitor's clock through the clock block of its settings image, in a separate explicit session (START, settings-image read, confirmation, one block write, END). The session order, gate, backup and outcomes are in [safety](safety.md#clock-block-write); the user flow is in [usage](usage.md#sync-clock). Layouts and framing below are source-derived and checked with synthetic tests and the `sync-clock` fixtures of the [Omron sandbox](omron-sandbox.md#clock-sync-fixtures); only the plain-WLP HEM-7380T1-EOSL has acknowledged and applied this write from OpenPressure ([hardware validation](hardware-validation.md#confirming-clock-sync)); no other physical monitor has received it.

### Clock-block layouts

`ClockBlock` maps an exact resolved identity to its layout. Offsets are in the logical settings image read in the same session (on 14-byte maps after un-swapping byte pairs). The block's six clock bytes are year − 2000, month, day, hour, minute and second; the checksum is the 8-bit additive sum of the block bytes before it; the block's last byte is reserved and kept. A stored clock with an out-of-range field or a nonexistent date counts as unset. A block whose checksum does not hold is never written; an erased block (all `FF`) is written only on the layouts marked below, matching where Omron's code accepts one. HEM-7380T1-EOSL/EBK, HEM-7196T1-FLE/FLEO, HEM-7530T and HEM-7600T refuse a block 3 with a bad checksum in Omron's code and in OpenPressure's index and registration paths, so an erased block there ends the session as unreadable settings.

| Identities | Settings image read | Block in image | Clock bytes | Checksum byte | Write address and count | Byte order on the wire | Erased block written |
| --- | --- | --- | --- | --- | --- | --- | --- |
| HEM-7150T, HEM-7155T, HEM-7156T, HEM-7342T, HEM-7361T | 68 bytes at `0x10` | 44–59 | 52–57 | 58 | `0x80`, 16 | As read | Yes |
| HEM-7380T1-EOSL, HEM-7380T1-EBK, HEM-7196T1-FLE, HEM-7196T1-FLEO | 68 bytes at `0x10` | 44–59 | 52–57 | 58 | `0x80`, 16 | As read | No |
| HEM-6232T | 68 bytes at `0x260` | 44–59 | 52–57 | 58 | `0x2D0`, 16 | Adjacent byte pairs swapped | Yes |
| HEM-7530T | 68 bytes at `0x260` | 44–59 | 52–57 | 58 | `0x2D0`, 16 | Adjacent byte pairs swapped | No |
| HEM-7600T | 38 bytes at `0x260` | 20–29 | 22–27 | 28 | `0x29A`, 10 | Adjacent byte pairs swapped | No |
| HEM-7322T, HEM-7377T1 | No documented clock block; blocked | | | | | | |

The write address is the settings staging address Omron's code writes to, not the address the block was read from (for example image bytes 44–59 come from `0x3C`, and the block is written to `0x80`). For the legacy models it comes from Omron Connect 2026.09.03's post-transfer settings writes in the [sandbox](omron-sandbox.md#post-transfer-settings-writes) with synthetic memory. For the X7 it is the block-3 stage of [profile registration](safety.md#x7-profile-registration) from the original EOSL assets; EBK's assets are identical apart from the model ID. The X7 standalone write is that registration block-3 frame without the user-bit change: byte 48 is copied unchanged, and no prefix write precedes it.

### Clock-block write frame

`VendorClockWrite` builds one frame from the fresh image and the written clock (target + 1 s):

```text
len 01 C0 addressHi addressLo count data[count] 00 XOR
```

`len` is the frame length (24 for a 16-byte block, 18 for HEM-7600T), and `XOR` makes the XOR of the whole frame zero. Only the clock bytes and checksum differ from the image; on 14-byte maps the data are swapped back into wire order. Four-channel legacy models receive the frame in 16-byte chunks, each on its own TX channel in index order (16 + 8 bytes on TX0 and TX1, or 16 + 2 for HEM-7600T); the next chunk follows the previous write's success callback. The X7 receives it as one 24-byte write on its WLP TX characteristic. `DeviceWritePolicy.validateVendorClockBlock` and `validateX7ClockBlock` check service, channel, the write-aspect gate and that the payload is exactly the plan's next chunk, consuming that permit last.

The acknowledgment is either the compact 8-byte form or a full echo of the frame: `len 81 C0 addressHi addressLo count [data] 00 XOR`. Legacy fragments are joined from the RX channels in channel order; the X7 reply is one notification whose first byte is its length. Opcode, flags, address, count, zero status and XOR must match, and a full echo must repeat every data byte. Anything else is rejected without retry, and END still follows.

Omron Connect has no standalone clock sync. It writes the clock block only as part of its settings writes after every transfer, and always writes the index prefix (`0x54`, or `0x2A4`/`0x286` on 14-byte maps) first. OpenPressure writes the clock block alone and never the prefix. The HEM-7380T1-EOSL accepted and applied a clock-block write without the preceding prefix write; whether other physical monitors do is unverified.

## Independently recovered STP cryptography

These native wire observations are implemented in Java using platform crypto primitives:

| Routine / virtual address | Behavior |
| --- | --- |
| `Inner::prepare_pair_req`, `0x299a8` | Body `01`, 7 random bytes, 16 random bytes, P-256 public X/Y as 32-byte little-endian coordinates; 88 bytes total |
| `Inner::process_packet_in`, `0x29cc0` | Response `81` exactly 88 bytes; `85` and `86` exactly 45 bytes; rejects non-increasing incoming counters |
| `Inner::process_pair_resp`, `0x29e80` | Reverses peer coordinates and performs P-256 ECDH |
| `Inner::prepare_enc_req`, `0x29bc8` | Body `05`, local challenge 16, SKD contribution 8, IV contribution 4, reserved zeros 16; 45 bytes |
| `Inner::process_enc_resp`, `0x29f68` | Pairing LTK via AES-CMAC, session key from peer SKD then local SKD, encrypted challenge |
| `Inner::process_challenge_resp`, `0x2a168` | Authenticates CCM and compares first 16 plaintext bytes with local challenge |
| `Inner::po`, `0x297ec` | Data `C0`, uint32 LE counter, ciphertext, 8-byte MIC; payload limit 231 |
| `omsec_hal_ccm_encrypt/decrypt`, `0x2a5f8` / `0x2a640` | Four authenticated-data bytes, eight tag bytes |

The GATT wrapper prepends `70` to outgoing handshake bodies and strips response prefix `F0`; `FF` denotes an error. The second response byte is normally native opcode `81`, `85` or `86`, not a universal zero status byte.

With ECDH shared X coordinate `W` as 32 big-endian bytes, 16-byte pairing randoms `Nphone/Ndevice`, and 7-byte random transcript fields `Aphone/Adevice`:

```text
SALT = 6c888391aaf5a53860370bdb5a6083be
T    = AES-CMAC(SALT, W)
LTK  = AES-CMAC(T, 01 || ASCII("btle") || Nphone || Ndevice || Aphone || Adevice || 01 00)
SK   = AES-CMAC(LTK, SKDdevice[8] || SKDphone[8])
```

The seven-byte fields are random in the inspected request builder; they are not assumed to be actual Bluetooth addresses. SALT is a protocol constant, not a distributed pairing secret.

CCM nonce is 13 bytes:

```text
uint32LE(counter) || direction || IVdevice[4] || IVphone[4]
```

Direction is `80` for phone transmission, `00` for device transmission. Tag size is 8, length-field size 2. Authenticated data is the four-byte LE counter. The initial challenge uses counter/authenticated data zero. Challenge plaintext is the peer's 16-byte challenge, 16 zero bytes and 4 fresh random bytes. Normal data starts at counter 1; accepted receive counters must strictly increase.

The inspected Java wrapper applies application encryption only to proprietary `ecbe3980…` / FE4A service characteristics, not standard BP, Current Time or Optional Service characteristics. OpenPressure allows the exact STP handshake but exposes no general STP vendor-command transmit API. Additional link-security requirements remain a hardware question. Standard CMAC/CCM vectors and synthetic fresh-pair/saved-key peers test recovered behavior; they do not replace interoperability testing or independent cryptographic review.

## Automatic-transfer source evidence

The inspected original app watches advertisements for changed per-user sequence metadata and then requests history. Advertisements do not carry the decoded BP values. Source paths in the same hashed APK:

- `com.omronhealthcare.foresight.modulemanager.connectivitymanager.mappers.DeviceDataMapperKt.c()` enables auto-sync for every newly saved device except categories 6 (pulse oximeter) and 19 (thermometer). `DeviceDataMapperKt.a()` routes device type 2, the WLP blood pressure monitors and scales, to `OmronDeviceAutoSync`; type 1 goes to the HeartGuide manager and other types to `TelehealthAutoSync`.
- `com.omronhealthcare.connectivitylibrary.autosync.OmronDeviceAutoSync.m()` schedules `N()`, selecting `AUTO_TRANSFER`, saved serial/user/resume, timeout 0 and a matching scan callback.
- Completion returns through `BaseOmronConnectivity.I()` and the restart callback. `com.omronhealthcare.foresight.modulemanager.connectivitymanager.ConnectivityManager.H0()` supplies 180000 ms normally, 60000 for device type 2 and zero on initial foreground start. This is scanner restart delay, not periodic GATT BP polling.
- `ogsc.a.b()` builds the filter. One condition matches a positive advertised sequence that differs from the saved next sequence minus one (zero wraps to 65535), an unset clock or a forced transfer; a second condition rejects streaming mode. `OHQBleManager.c()` evaluates it against the layouts below.
- Telehealth models such as HEM-9200T do not use this metadata. `TelehealthCommLibManager.h()` connects directly to the saved address with a 60000 ms wait, and `jp.co.ohq.ble.OHQDeviceManager.f()` removes the parsed `EachUserData` structure from blood pressure scan results.
- `ibeacon_support=true` appears in 146 of the 190 per-model `DeviceConfig.sys` files, but no inspected communication or connectivity class reads it. It is not the automatic-transfer switch.

Offsets follow Android's removal of company ID `020E`: byte 0 is the type and byte 1 the flags. For every type except 3, flag bits are 2 clock unset, 3 pairing, 4 streaming, 5 standard/service-UUID mode and 6 forced transfer, and `(flags & 3)+1` is the user count.

| Type | Per-user data and other fields | Original trigger |
| --- | --- | --- |
| 1, 2, 6 | uint16 LE last sequence at `2+3*i`, stored-record count at `4+3*i`; the type-6 error trailer is separate | Changed positive sequence |
| 3 | No sequences; byte 2 is a result identifier, flag bits 4–5 a guidance mode | Any configured sequence filter matches |
| 8 | Byte 3 category, bytes 4–5 LE model ID, uint16 LE sequence at `6+2*i`; exact length 10 for one user or 13 for two | Changed positive sequence |
| 9 | Byte 4 category, bytes 5–6 LE model ID, uint16 LE sequence at `7+2*i`; exact length `7+2*users` | Changed positive sequence |

Byte 2 of types 8/9 holds additional pairing flags. Record count does not necessarily mean unread count, and types 8/9 carry none. These layouts establish what the original app accepts, not which type a particular firmware emits: only type 6 has been captured, from the tested EOSL cuff.

OpenPressure checkpoints changed sequence/count metadata from types 1/2/6 for saved, bonded X7 and verified vendor-memory monitors, then runs a bounded read-only transfer. Types 3/8/9 are parsed with the exact lengths above for scan details but never start an import: type 3 has no sequences, and types 8/9 lack the record counts used for checkpoints and indicate the encrypted X7 path, whose cuff authorization is not attempted in the background. OpenPressure does not reproduce the original app's settings-write triggers. Operational policy is in [automatic imports](automatic-import.md); write restrictions and exact registration source evidence are in [safety](safety.md).

## Independent source comparison

The [pinned omblepy audit](omblepy-comparison.md) compares framing, X7 records, other device maps and settings writes. It confirms the existing X7 layout while distinguishing older WLP unlock/channel workflows implemented separately from X7. Original EOSL evidence takes precedence where the parsers differ.
