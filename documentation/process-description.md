# Process Description

[Back to project overview](../README.md) · [System Architecture](system-architecture.md)

## 1. Process objective

Prepare a liquid batch using a configurable recipe of water, solution A and solution B, regulate its temperature and mixing speed, and distribute the batch to one of three production buffer tanks. Production demand is represented by independent simulated consumption from these tanks.

![Process overview](../screenshots/01-overview.png)

## 2. Equipment and material flow

```mermaid
flowchart TD
    W[TK101 - Water] --> V1[XV101]
    A[TK102 - Solution A] --> V2[XV102]
    B[TK103 - Solution B] --> V3[XV103]
    V1 --> T[TK201 - Mixing tank]
    V2 --> T
    V3 --> T
    M[M201 - Mixer] -.-> T
    H[EH201 - Heater] -.-> T
    T --> P[P201 - Transfer pump]
    P --> V4[XV301]
    P --> V5[XV302]
    P --> V6[XV303]
    V4 --> D1[TK301 - Line 1]
    V5 --> D2[TK302 - Line 2]
    V6 --> D3[TK303 - Line 3]
```

| Equipment | Configured limit or nominal rate |
| --- | ---: |
| TK101 / XV101 | 500 L / 10 L/s |
| TK102 / XV102 | 300 L / 5 L/s |
| TK103 / XV103 | 300 L / 5 L/s |
| TK201 | 200 L physical capacity, 180 L operating maximum |
| M201 | Up to 1,000 rpm |
| EH201 | 0–100% heater command |
| P201 | 10 L/s |
| TK301, TK302, TK303 | 200 L each |
| Line 1, Line 2, Line 3 | 0.10, 0.15, 0.20 L/s respectively |

All capacities, flows and process dynamics are model parameters, not measured characteristics of physical equipment.

## 3. Recipe handling

| Preset | Recipe ID | Water (L) | Solution A (L) | Solution B (L) | Mix (s) | Speed (rpm) | Temp. (°C) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Standard | 1 | 100 | 30 | 20 | 30 | 500 | 25 |
| Medium | 2 | 80 | 40 | 30 | 45 | 750 | 30 |
| Intensive | 3 | 60 | 50 | 40 | 60 | 1,000 | 35 |

Each preset requests 150 L. The HMI also supports custom recipe records. The record number in WinCC is separate from the recipe ID field. Runtime-created records may not be included in the engineering archive.

Recipe selection and transfer to the PLC are separate operations. `DB_Recipe` holds requested values; `DB_ActiveRecipe` is copied when the PLC accepts a new batch. A recipe change therefore applies to a subsequent accepted batch, not to an ongoing one.

| Validation error code | Condition |
| --- | --- |
| 0 | No validation error |
| 1 | Negative ingredient quantity |
| 2 | Total requested volume is not positive |
| 3 | Total requested volume exceeds 180 L (configured maximum) |
| 4 | Mixing time outside the allowed positive range, up to 3,600 s |
| 5 | Mixer speed outside the allowed positive range, up to 1,000 rpm |
| 6 | Temperature outside 20–40 °C |

![Recipe management and validation](../screenshots/02-recipes.png)

## 4. Automatic sequence

| Step | State | Transition or behavior |
| ---: | --- | --- |
| 0 | IDLE | Evaluate valid recipe, available ingredients, empty mixer and destination demand/capacity before accepting a new batch. |
| 10 | DOSING WATER | Request XV101 until water PV reaches the active water setpoint. |
| 20 | DOSING SOLUTION A | Request XV102 until solution A PV reaches its setpoint. |
| 30 | DOSING SOLUTION B | Request XV103 until solution B PV reaches its setpoint. |
| 40 | MIXING / HEATING | Run M201 and enable closed-loop heating when permitted. Accumulate qualifying mixing time. |
| 50 | TRANSFER ROUTE | Request the selected distribution valve and confirm the route. |
| 60 | TRANSFERRING | Run P201 through the selected route until the mixer is emptied. |
| 70 | BATCH COMPLETE | Increment the completed-batch counter and return to idle. |

Dosing comparisons use a 0.001 L tolerance in the sequence. Mixing time is accumulated on 100 ms cycles while the mixer is running and temperature and speed are within the configured tolerances (±0.2 °C and ±10 rpm). The count represents accumulated qualifying time, rather than total time spent heating.

Distribution demand is evaluated below a configurable 25% fill threshold. The controller selects an eligible low-level destination with capacity for the batch, prioritizing the lowest level. This destination is used for the automatic transfer. Consumption continues independently while the corresponding line is enabled.

![Automatic mixing and heating](../screenshots/05-automatic-mixing-heating.png)

![Automatic transfer to TK301](../screenshots/06-automatic-transfer.png)

![Completed batch and next dosing sequence](../screenshots/07-completed-batches.png)

## 5. Operating modes and manual handling

| Mode | Behavior |
| --- | --- |
| STOP (0) | Prevents batch and manual equipment operation. Independent line consumption may continue. |
| MANUAL (1) | Permits manual requests when the sequence is idle and the relevant process conditions are satisfied. |
| AUTOMATIC (2) | Permits automatic execution after START and satisfaction of process conditions. |

The separate automatic STOP command pauses sequence execution while preserving the step. START can resume an interrupted batch when permissions are restored. To abandon a batch, select STOP mode and issue ABORT BATCH; this resets sequence state but does not drain the mixer. Manual draining is demonstrated only as a simulation exercise. A physical plant would require a dedicated reject or recovery procedure for incomplete product.

The manual dosing and transfer selectors permit one selected dosing valve and one selected distribution route respectively. Pump operation requires a confirmed route and liquid in the mixer. Dosing is limited by available source material and mixer capacity. Manual transfer does not increment the automatic batch counter.

![Manual equipment controls](../screenshots/04_manual_equipment_control.png)

![Manual transfer completed](../screenshots/03_manual_transfer_completed.png)

The final manual-transfer demonstration moved 140 L of simulated incomplete batch liquid toward TK303. The mixer reached 0 L, TK303 displayed 132 L at capture time, and the automatic batch counter remained 1. The difference is consistent with independently enabled line consumption during and after transfer.

## 6. Simulation model

`FB_Simulation` executes with a fixed model time increment of 0.1 s. Its principal equations and rules are:

- Valve position feedback and motor running feedback follow the corresponding commands immediately in the model.
- Dosed volume per cycle is limited by nominal flow × time increment, source availability and remaining mixer capacity. In automatic operation it is also limited by the remaining ingredient setpoint.
- Transfer volume per cycle is limited by nominal pump flow × time increment, mixer contents and destination free capacity. Exactly one open distribution path is required for simulated transfer.
- Enabled production lines subtract their nominal consumption × time increment, with a lower limit of zero.
- Simulated speed follows the mixer speed command within the configured speed limit when the motor is running.

The simplified thermal model is:

```text
T_next = T + (0.5 * HeaterPower / 100 - 0.02 * (T - 20)) * dt
```

Here T is temperature in °C, HeaterPower is the simulated percentage output, and dt is 0.1 s. An empty mixer resets the model temperature to 20 °C. These coefficients define demonstration dynamics; they are not an identified physical model.

The heater is gated by automatic temperature-control conditions, running mixer feedback, liquid presence, no PID error and temperature below 42 °C. The PI controller configuration is shown [here](../screenshots/15-pid-controller.png).

## 7. Alarms and production supervision

The HMI displays active alarms and warnings for equipment faults, PID error, simulated emergency stop, overtemperature, invalid recipes, insufficient material and low distribution tank levels. Fault acknowledgement is separate from resetting the underlying fault. The overtemperature alarm uses a latch and a reset condition requiring STOP mode and temperature at or below 40 °C.

Line enable/disable commands govern consumption in the process model. They do not constitute physical downstream isolation or safety functions. A line marked ACTIVE is enabled for consumption; if its buffer is empty, the modeled consumption cannot reduce the volume further.

![Production supervision](../screenshots/10-production-lines.png)

Historical trends and CSV data provide evidence of modeled process operation. The eight logged variables are temperature PV and SP, heater output, mixer speed, and volumes in TK201, TK301, TK302 and TK303.

![Historical trends](../screenshots/09-process-trends.png)

## 8. Scope and limitations

This project demonstrates automatic and manual process control in S7-PLCSIM and HMI simulation. It does not certify product quality, real process capacity, physical equipment performance or functional safety. Manual recovery of incomplete batches, fault injection, real sensor feedback and plant commissioning require separate engineering and validation before any physical deployment.
