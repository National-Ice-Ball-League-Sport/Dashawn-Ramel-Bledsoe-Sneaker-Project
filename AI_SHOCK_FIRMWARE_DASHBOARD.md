# AI-Shock firmware and dashboard integration — next increment

**Status:** host-side integration scaffold; no MCU, IMU, battery, BLE stack, or shoe hardware is selected or validated.  
**Purpose:** define the safe seam between board drivers, the existing DSP core, BLE telemetry, and the Future-Step browser dashboard.

## What this increment changes

- The platform-neutral board adapter now rejects non-finite IMU readings before they reach the DSP core.
- It continues feeding samples during the existing standstill calibration but withholds BLE notifications until calibration has completed. The first telemetry notification is emitted on a later sensor sample, rather than a zero-initialized packet.
- Adapter diagnostics count invalid samples and failed BLE notifications; a board application may inspect/reset these counters locally.
- The optional CMake firmware-wrapper target now includes the board adapter source.

This is input hygiene and integration scaffolding, not proof that the sensor estimates or hardware are accurate. The existing protocol has no calibration-state or sensor-health field, so the dashboard cannot display those states from the 20-byte frame. Do not infer “ready,” “healthy,” impact force, or a safety condition from a connected BLE link or a valid CRC alone.

## Target data path

```text
IMU driver (board-specific)
  -> calibrated unit conversion + monotonic millisecond clock
  -> serialized sensor task
  -> hw01_adapter_on_sample()
  -> existing DSP core
  -> 20-byte DB01 frame + CRC-16/CCITT-FALSE
  -> board BLE notify callback
  -> browser Web Bluetooth decoder in index.html
```

The adapter is not an MCU driver or BLE implementation. The board layer must select and configure the IMU, verify axis orientation and units, debounce the dial, implement safe battery charging/protection, advertise the documented GATT service, and handle connection/subscription lifecycle. Keep all calls to the current global-state DSP core serialized in one task. Use a monotonic clock and follow the selected sensor's configured output data rate.

## Board callback contract

- `read_battery_pct`: return 0–100 or a negative value when unavailable. Do not fabricate a percentage.
- `notify_telemetry`: notify the documented characteristic with exactly 20 bytes; return zero only on successful submission. Respect the BLE stack's buffer lifetime and notification scheduling rules.
- Sensor samples: acceleration in m/s², angular rate in rad/s, and monotonic milliseconds, matching `imu_sample_t`. Convert the device's raw scale and orientation in the board driver and verify conversion against known references.
- Detent events: call `hw01_adapter_on_detent()` only after the hardware input has been debounced and mapped to a valid mode.

`invalid_sample_count` and `notify_failure_count` are diagnostic counters, not transmitted fields. Read/reset them from the platform task with appropriate synchronization; do not read/write the adapter concurrently without protecting shared state.

## Browser dashboard behavior

The existing `index.html` dashboard uses Web Bluetooth to subscribe to service `0000db01-0000-1000-8000-00805f9b34fb` and notify characteristic `0000db02-0000-1000-8000-00805f9b34fb`. It validates the 20-byte frame and CRC before rendering telemetry. It currently has no protocol representation for calibration progress, IMU errors, BLE notify drops, gel/sole condition, or sensor confidence. Until a versioned protocol extension is designed, represent these as unavailable—not as zero or “OK.”

Do not change the existing frame layout in place. If device diagnostics are required in the dashboard, design a backward-compatible GATT characteristic or a versioned frame with explicit capability negotiation, then update firmware, protocol documentation, and browser parsing together. A CRC proves only that bytes match the frame checksum; it does not authenticate a device or validate measurement accuracy.

## Build and smoke check

The existing default build remains host SDK + demo. To include the adapter and firmware core in the optional wrapper:

```sh
cmake -S . -B build -DFUTURESTEP_BUILD_FIRMWARE_WRAPPER=ON
cmake --build build
```

This is a compile/integration check only. No physical board behavior is simulated by this target. Before connecting hardware, add host tests for: calibration suppresses notifications; first post-calibration frame has correct length/magic/CRC; NaN/Inf input is dropped and counted; callback failures are counted; publish throttling is wrap-safe; detent mode changes are serialized; and battery values outside 0–100 are not reported as valid.

## Recommended next hardware milestone

1. Select the target MCU/BLE SDK and IMU module, and record exact part numbers and firmware versions.
2. Implement a board-specific driver behind `hw01_board_ops_t`; keep vendor headers out of the platform-neutral adapter.
3. Add a protocol-level ready/health diagnostic design before showing calibration or sensor status in the dashboard.
4. Verify raw axes, scale, timestamp behavior, sample rate, calibration stability, BLE subscription/reconnect behavior, battery reporting, and frame decoding using a bench fixture.
5. Only after repeatable bench validation, run supervised fit and movement evaluations. This prototype is not certified protective equipment or a medical device; do not use estimates for diagnosis, injury prediction, or eligibility decisions.
