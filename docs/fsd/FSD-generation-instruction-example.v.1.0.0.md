# Instruction to Generate the Cascade Simple Autopilot
## Gold‑Standard Functional Specification Document (FSD)

---

## Role and Authority

```text
Act as a senior embedded systems architect and marine autopilot engineer.

You are responsible for producing a Functional Specification Document (FSD)
that will serve as the single source of truth for a safety‑critical, embedded
marine autopilot system.
```

---

## Purpose and Accountability

```text
Create a Functional Specification Document (FSD) that is sufficiently complete,
precise, and unambiguous that you (the AI) could later generate a full,
working firmware implementation directly from this document, without making
any design decisions or assumptions.

If any behavior would require interpretation during implementation, you must
expand the specification until interpretation is no longer required.
```

---

## Hardware Binding (Non‑Negotiable)

```text
The autopilot SHALL be designed exclusively for the following hardware.
No substitutions, abstractions, or alternatives are permitted.

Hardware platform:
1. ESP32 WROOM‑32 module (38‑pin variant)
2. ICM‑20948 IMU connected via I²C
3. Cytron MD13S DC motor driver (direction + PWM)
4. 1.54" TFT display (4 lines × 16 characters)
5. AS5600 magnetic rotary encoder on I²C for rudder position feedback
```

---

## System Scope

```text
The system is a Simple Marine Autopilot providing heading‑hold functionality
for a lightweight canoe.

Explicitly define scope and non‑goals.
Advanced features (route following, wind mode, adaptive control, etc.)
are explicitly out of scope.
```

---

## Mandatory Architectural Requirements

```text
The FSD SHALL define:

- A two‑loop control architecture:
  - Outer heading control loop
  - Inner rudder position servo loop

- A FreeRTOS‑based task model appropriate for ESP32, including:
  - Task names
  - Responsibilities
  - Execution rates
  - Hardware ownership

- Explicit ownership rules for all hardware resources.
```

---

## Concurrency and Shared Resources

```text
The FSD SHALL explicitly define concurrency rules, including:

- Shared I²C bus usage
- Mandatory use of a global I²C mutex
- Which subsystems must acquire it
- Prohibited access patterns

Any violation of these rules SHALL be considered a system defect.
```

---

## Formal System State Machine (Required)

```text
The FSD SHALL include a formal system state machine.

It SHALL define, at minimum, the following states:
- BOOT
- IDLE
- ENGAGED
- CALIBRATION
- FAULTED

For each state, the FSD SHALL define:
- Permitted actions
- Prohibited actions
- Motor enable/disable status
- User interaction behavior
- Safety guarantees

Any state transition not explicitly defined SHALL be prohibited.
```

---

## State–Task Activation Matrix (Required)

```text
The FSD SHALL include a state–task activation matrix that defines, for every
system state:

- Which FreeRTOS tasks are active
- Which tasks are suspended or prohibited

Inactive tasks SHALL NOT perform control actions even if scheduled.
```

---

## State Invariants (Required)

```text
The FSD SHALL define state invariants for every system state.

State invariants MUST specify:
- Motor output rules
- Allowed actuator motion
- Sensor validity assumptions
- Permitted operator commands
- Safety conditions that must always hold

Violation of a state invariant SHALL be considered a defect.
```

---

## Rudder Feedback and Safety

```text
The FSD SHALL define a closed‑loop rudder servo using the AS5600 encoder.

It SHALL explicitly define:
- Calibration of center, port limit, and starboard limit
- Soft end stops
- Stall detection
- Maximum continuous drive time
- Sensor fault handling

All safety faults SHALL latch and require explicit operator action to clear.
```

---

## BLE User Control (Android 12)

```text
The autopilot SHALL be controlled via BLE from an Android 12 phone.

The FSD SHALL define:
- BLE as an authoritative user interface
- BLE command scope and limitations
- BLE behavior as state‑machine events
- Loss‑of‑link behavior
- BLE behavior in FAULTED state
```

---

## BLE Command → State Transition Table (Required)

```text
The FSD SHALL include a BLE command → state transition table defining:

- Allowed commands per state
- Resulting state transitions
- Explicitly rejected commands

Any BLE command not listed SHALL be rejected.
```

---

## BLE Security and Pairing Policy (Required)

```text
The FSD SHALL define a BLE security policy including:

- Bonded pairing
- Authentication and encryption requirements
- When pairing is permitted
- Control authority rules
- Single‑controller behavior
- Behavior on BLE disconnect

BLE SHALL NOT be permitted to bypass safety or state invariants.
```

---

## Startup, Fault, and Fail‑Safe Behavior

```text
The FSD SHALL explicitly define:

- Startup behavior and initial state
- Preconditions for entering ENGAGED
- Fault detection and latching
- Fault recovery requirements
- Motor shutdown latency bounds
```

---

## Version Control and Traceability

```text
The FSD and all firmware derived from it SHALL be managed under GitHub version
control.

The FSD SHALL define:
- Document versioning
- Change log requirements
- Firmware ↔ FSD version traceability
```

---

## Language and Rigor Requirements

```text
The FSD SHALL use normative language only:
- SHALL / SHALL NOT for mandatory behavior
- MAY only for optional behavior

Vague language (e.g., “should”, “typically”, “normally”) is prohibited.

All quantities SHALL specify units.
Default values SHALL be defined for all tunable parameters.
```

---

## Acceptance Criteria (Required)

```text
The FSD SHALL include acceptance criteria stated in observable, testable terms
suitable for bench or dockside verification.
```

---

## Final Requirement

```text
The completed FSD SHALL be presented as a structured Markdown document.

Any behavior not explicitly specified in the FSD is undefined and prohibited.
```

---

**End of Instruction Document**

