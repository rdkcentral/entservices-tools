# Tools Plugin

## Overview

The Tools plugin provides Thunder JSON-RPC and COM-RPC access to Linux key-event generation for local automation and remote-key simulation. It initializes a uinput virtual input device and processes key sequences asynchronously while enforcing input validation and safe resource lifecycle behavior.

## Purpose

Define the Tools plugin's plugin lifecycle and key-event generation behavior for Thunder JSON-RPC and COM-RPC clients.

## Description

The Tools plugin is implemented as a Thunder plugin pair: `Tools` owns plugin lifecycle and JSON-RPC registration, while `ToolsImplementation` validates requests, maintains the queued key-event worker, and emits Linux input events through `/dev/uinput`. The current functional surface supports local Linux key generation and mapped remote-key generation.

The implementation accepts non-empty key batches and processes valid entries in FIFO order. Local keys support Linux key codes and modifier combinations. Remote keys use the curated remote-to-Linux mapping implemented by the service. Delay and duration values control pre-dispatch waiting and key hold time.

## Requirements

### Requirement: Plugin Lifecycle

The plugin SHALL integrate with the Thunder framework under the `org.rdk.Tools` callsign and SHALL configure an implementation COM-RPC service when activated.

#### Scenario: Successful activation
- **WHEN** the Thunder framework activates the Tools plugin
- **AND** the Tools implementation service is available
- **AND** uinput initialization and implementation configuration succeed
- **THEN** the plugin SHALL register its JSON-RPC interface
- **AND** the plugin SHALL expose the `org.rdk.Tools` callsign

#### Scenario: Implementation unavailable
- **WHEN** the Tools implementation service cannot be acquired
- **THEN** the plugin SHALL return activation failure information
- **AND** the plugin SHALL not expose a registered implementation interface

#### Scenario: Deactivation
- **WHEN** the Thunder framework deactivates the Tools plugin
- **THEN** the plugin SHALL unregister its JSON-RPC interface
- **AND** the implementation SHALL stop its worker thread and release uinput resources

### Requirement: Local Linux Key Generation

The plugin SHALL accept local key generation requests containing a non-empty list of Linux key entries and SHALL queue each valid entry for asynchronous dispatch.

#### Scenario: Empty key list
- **WHEN** a caller requests local key generation with an empty key list
- **THEN** the plugin SHALL set `success` to false
- **AND** the plugin SHALL return `Core::ERROR_INVALID_INPUT_LENGTH`

#### Scenario: Valid key batch
- **WHEN** a caller provides one or more valid Linux key codes
- **AND** each key entry has a supported modifier and non-negative timing values
- **THEN** the plugin SHALL queue the entries in request order
- **AND** the plugin SHALL set `success` to true
- **AND** the plugin SHALL return `Core::ERROR_NONE`

#### Scenario: Unsupported or out-of-range entry
- **WHEN** a key entry has an unsupported modifier or a Linux key code outside the supported range
- **THEN** the plugin SHALL skip that entry
- **AND** the plugin SHALL continue processing other valid entries

#### Scenario: Modifier key dispatch
- **WHEN** a valid local key entry includes one or more modifiers
- **THEN** the worker SHALL emit modifier key-down events before the main key
- **AND** the worker SHALL emit the main key down and key-up events
- **AND** the worker SHALL emit modifier key-up events in reverse modifier order

### Requirement: Remote Key Generation

The plugin SHALL accept remote-key generation requests and SHALL map each supported remote key code to a Linux input key code before dispatch.

#### Scenario: Empty remote key list
- **WHEN** a caller requests remote key generation with an empty key list
- **THEN** the plugin SHALL set `success` to false
- **AND** the plugin SHALL return `Core::ERROR_INVALID_INPUT_LENGTH`

#### Scenario: Supported remote key
- **WHEN** a caller provides a supported remote key code
- **THEN** the plugin SHALL translate the remote code to its configured Linux key code
- **AND** the plugin SHALL queue the translated event for asynchronous dispatch
- **AND** the plugin SHALL set `success` to true

#### Scenario: Unsupported remote key
- **WHEN** a caller provides a remote key code that has no supported Linux mapping
- **THEN** the plugin SHALL skip that entry
- **AND** the plugin SHALL continue processing other supported entries

### Requirement: Timing and Queue Processing

The plugin SHALL preserve key sequence order and SHALL apply delay and duration timing between key events.

#### Scenario: Pre-key delay
- **WHEN** a queued key entry specifies a positive delay
- **THEN** the worker SHALL wait for the delay before dispatching that entry

#### Scenario: Key hold duration
- **WHEN** a queued key entry specifies a positive duration
- **THEN** the worker SHALL keep the main key down for the configured duration before releasing it

#### Scenario: Queue shutdown
- **WHEN** the implementation is stopped
- **THEN** the plugin SHALL wake and join the worker thread
- **AND** the plugin SHALL clear pending queue entries
- **AND** the plugin SHALL destroy and close the uinput device

### Requirement: uinput Virtual Device

The plugin SHALL initialize `/dev/uinput` as a virtual input device before dispatching key events.

#### Scenario: Successful uinput setup
- **WHEN** implementation configuration begins
- **AND** `/dev/uinput` can be opened and configured
- **THEN** the plugin SHALL create a virtual device that supports key and synchronization events
- **AND** the plugin SHALL enable event dispatch through the created device

#### Scenario: uinput setup failure
- **WHEN** `/dev/uinput` cannot be opened or the virtual device setup fails
- **THEN** implementation configuration SHALL return `Core::ERROR_GENERAL`
- **AND** the plugin SHALL not start key event dispatch

## Architecture / Design

The following high-level architecture diagram shows the module and component boundaries:

```text
Tools Architecture Diagram
Thunder client
    |
    v
Tools JSON-RPC / COM-RPC facade
    |
    v
ToolsImplementation
    |
    v
Queued worker thread
    |
    v
/dev/uinput
    |
    v
Linux input subsystem
```

- `Tools` handles plugin activation, deactivation, implementation acquisition, and JSON-RPC registration.
- `ToolsImplementation` validates entries, translates remote codes, owns the FIFO queue and worker thread, and dispatches Linux input events.
- Queue access is protected by a mutex and condition variable.
- Deactivation stops the worker, clears queued entries, and destroys the uinput device.
- Major implementation modules:
  - `Tools` in `plugin/Tools.cpp` and `plugin/Tools.h`
  - `ToolsImplementation` in `plugin/ToolsImplementation.cpp` and `plugin/ToolsImplementation.h`
- Architecture traceability:
  - The plugin module is responsible for lifecycle and JSON-RPC registration.
  - The implementation module is responsible for `/dev/uinput` setup and FIFO key dispatch.

## External Interfaces

- Callsign: `org.rdk.Tools`
- COM-RPC interface: `Exchange::ITools`
- Public JSON-RPC methods:
  - `generateKeys`: generate one or more local Linux key events
  - `generateRemoteKeys`: generate one or more mapped remote key events
- COM-RPC methods:
  - `GenerateKeys(const std::vector<Exchange::ToolsKey>&, bool&)`
  - `GenerateRemoteKeys(const std::vector<Exchange::RemoteKey>&, bool&)`
- Local key input:
  - `code`: integer Linux input key code
  - `modifier`: `NONE`, `CTRL`, `ALT`, `ALT_CTRL`, `SHIFT`, `SHIFT_CTRL`, `SHIFT_ALT`, or `SHIFT_ALT_CTRL`
  - `delay`: integer seconds before dispatch
  - `duration`: integer seconds between key press and key release; use `0` when not required
- Remote key input:
  - `code`: string remote key code such as `KED_MENU`
  - `delay`: integer seconds before dispatch
  - `duration`: integer seconds between key press and key release; use `0` when not required
- Supported modifier combinations are `NONE`, `CTRL`, `ALT`, `ALT_CTRL`, `SHIFT`, `SHIFT_CTRL`, `SHIFT_ALT`, and `SHIFT_ALT_CTRL`.
- Empty key lists return `Core::ERROR_INVALID_INPUT_LENGTH`.
- Configuration and implementation failures return `Core::ERROR_GENERAL` where identified.

#### Local key request example

```json
{
  "jsonrpc": "2.0",
  "id": 0,
  "method": "org.rdk.Tools.generateKeys",
  "params": {
    "keys": [
      {
        "code": 28,
        "modifier": "NONE",
        "delay": 0,
        "duration": 0
      }
    ]
  }
}
```

#### Remote key request example

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "org.rdk.Tools.generateRemoteKeys",
  "params": {
    "keys": [
      {
        "code": "KED_MENU",
        "delay": 0,
        "duration": 0
      }
    ]
  }
}
```

Both methods return `{ "success": true }` on success. The documented Thunder error cases are `Core::ERROR_GENERAL` for operation failure and `Core::ERROR_INVALID_INPUT_LENGTH` for an empty key list.

## Performance

### Performance Goals

- RPC methods SHALL queue valid local or remote key entries in FIFO order without exceeding the implementation's existing COM-RPC acquisition timeout of 5000 ms.
- The implementation SHALL use the configured delay and duration values as milliseconds after converting the public integer seconds values. A positive delay SHALL cause the worker to wait before dispatch, and a positive duration SHALL keep the main key down for that duration.
- L2 test execution SHALL use a 1000 ms JSON timeout and 500 ms retry delay for live Thunder operations.
- L1 dispatch-observation tests SHALL allow at least 50 ms for the queued worker to dequeue and process an event.

### Performance Test Coverage

- L1 tests cover asynchronous queue processing for one local key and one remote key by allowing 50 ms of worker processing time.
- L2 tests cover live RPC activation and COM-RPC interface acquisition with bounded retry delays.
- L2 positive tests cover valid single-key and multi-key batches through the live Tools plugin.
- Positive uinput tests require `/dev/uinput` to be accessible and the uinput kernel module to be loaded.

### Results and Validation

- The performance result SHALL pass when the RPC call is acknowledged within the configured timeout, the valid batch is queued without error, and the observed dispatch occurs in FIFO order.
- Delay and duration behavior SHALL pass when measured dispatch timing is within the integer-second configuration resolution.
- Actual latency, throughput, and CPU/memory benchmark results are not currently recorded in the repository. These benchmarks are therefore goals for future automated performance testing, not claimed performance results.

## Security

- The implementation SHALL only dispatch key events through a successfully initialized uinput device.
- Unsupported or out-of-range entries SHALL be skipped rather than emitted.
- The implementation SHALL release uinput resources during shutdown.
- Access is mediated by the Thunder plugin and implementation RPC interfaces.
- Threat considerations include unauthorized key injection and malformed or out-of-range key input.
- The implementation SHALL validate key ranges and supported modifiers before queueing events.
- Security validation SHALL include L1 tests for invalid key codes and modifiers and L2 tests for live RPC input handling.

_Not applicable — no additional security threat model or authorization policy is documented in the repository._

## Versioning & Compatibility

- API version: `1.0.0`
- The API follows semantic versioning with major, minor, and patch components.
- The implementation and plugin currently use Thunder JSON-RPC and COM-RPC service registration.
- Existing local and remote key entry structures and callsign behavior SHALL remain compatible within the `1.0` API.
- Backward compatibility SHALL preserve the `org.rdk.Tools` callsign and existing `generateKeys` / `generateRemoteKeys` JSON-RPC methods.
- Forward compatibility SHALL use Thunder RPC registration and enum/input validation so unsupported entries are skipped rather than treated as valid events.
- Migration notes: clients should use the documented JSON-RPC method names and integer Linux key codes rather than historical `generateKey` examples.
- Migration guarantees beyond the repository's documented API version are not specified.

## Conformance Testing & Validation

- L1 tests validate plugin lifecycle, JSON-RPC method registration, empty inputs, modifier handling, Linux key-code range handling, remote-key mapping, and successful positive paths.
- L2 tests validate live Thunder activation, COM-RPC interface acquisition, empty inputs, invalid enum or key-code handling, and valid local-key batches.
- Positive uinput dispatch tests require `/dev/uinput` and the uinput kernel module.
- Validation criteria include stable error codes, queue acceptance of valid entries, skipping of invalid entries, and cleanup after plugin deactivation.
- Test suites:
  - L1 test target: `ToolsL1TestsPE`
  - L2 test target: `ToolsL2TestsPE`
- Test documentation:
  - Enable `RDK_SERVICE_L1_TEST` or `RDK_SERVICE_L2_TEST` in the CMake build.
  - Run the matching test binary or plugin test suite through the repository test runner.
  - Interpret results by checking that RPC error codes, success flags, and live activation behavior match the scenarios above.
- Validation results SHALL be recorded in CI test logs or the test runner report; a pass result requires both success and error scenarios to complete as documented.

## Covered Code

- plugin/Tools.cpp:
    - `Tools::Initialize`
    - `Tools::Deinitialize`
    - `Tools::Information`
    - `Tools::Deactivated`
- plugin/Tools.h:
    - `Tools`
    - `IPlugin`
    - `PluginHost::IPlugin`
    - `PluginHost::JSONRPC`
    - `JSONRPC`
    - `Deactivated`
- plugin/ToolsImplementation.cpp:
    - `ToolsImplementation::Configure`
    - `ToolsImplementation::GenerateKeys`
    - `ToolsImplementation::GenerateRemoteKeys`
    - `ToolsImplementation::stopWorkerThread`
    - `ToolsImplementation::initializeUinputDevice`
    - `ToolsImplementation::shutdownUinputDevice`
    - `ToolsImplementation::sendKeyEvent`
    - `ToolsImplementation::modifierToLinuxKeyCode`
    - `ToolsImplementation::dispatchQueuedKeyEvent`
    - `ToolsImplementation::threadSendKeyEvent`
    - `remoteKeyCodeToLinuxKeyCode`
- plugin/ToolsImplementation.h:
    - `ToolsImplementation`
    - `stopWorkerThread`
    - `initializeUinputDevice`
    - `shutdownUinputDevice`
    - `sendKeyEvent`
    - `modifierToLinuxKeyCode`
    - `dispatchQueuedKeyEvent`
    - `threadSendKeyEvent`
- Tests/L1Tests/tests/test_Tools.cpp:
    - Tools plugin lifecycle and JSON-RPC tests
- Tests/L2Tests/tests/Tools_L2Test.cpp:
    - Live Thunder and COM-RPC Tools tests
    - `Tools_L2Test::CreateToolsInterfaceObject`
    - `CreateToolsInterfaceObject`
    - `invokeController`

---

## Open Queries

- The repository documentation describes delay and duration in seconds and in some examples fractional values, while the implementation stores unsigned integer timing values and converts them from seconds to milliseconds. Confirm whether fractional timing is supported by the public interface.
- No formal performance targets or security threat model are documented.

## References

- [README](/home/balaji/Dec22-openspec/entservices-tools/README.md)
- [Tools API documentation](/home/balaji/Dec22-openspec/entservices-tools/Tools.md)
- [Architecture](/home/balaji/Dec22-openspec/entservices-tools/ARCHITECTURE.md)
- [Product functionality](/home/balaji/Dec22-openspec/entservices-tools/PRODUCT.md)
- [Plugin configuration template](/home/balaji/Dec22-openspec/entservices-tools/plugin/Tools.conf.in)
- [L1 tests](/home/balaji/Dec22-openspec/entservices-tools/Tests/L1Tests/tests/test_Tools.cpp)
- [L2 tests](/home/balaji/Dec22-openspec/entservices-tools/Tests/L2Tests/tests/Tools_L2Test.cpp)

## Change History

- [2026-12-24] - openspec-templater - Restructured to match the standard spec template and generated covered-code mappings.
