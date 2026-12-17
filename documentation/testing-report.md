# Testing and Validation Report

[Back to project overview](../README.md) · [System Architecture](system-architecture.md) · [Process Description](process-description.md)

## 1. Purpose and scope

This report summarizes the compilation checks and functional scenarios demonstrated for the Automated Batch Processing System. Testing was performed in a simulation environment using Siemens TIA Portal V19, S7-PLCSIM and WinCC HMI simulation. The report distinguishes functions that were demonstrated from functions that remain unverified or are outside the scope of a software simulation.

The results apply to the project configuration and simulated process model. They do not constitute commissioning, performance qualification or safety validation of a physical installation.

## 2. Test environment

| Item | Configuration |
| --- | --- |
| Engineering software | Siemens TIA Portal V19 |
| PLC | SIMATIC S7-1500, CPU 1511-1 PN (`PLC_BatchStation`) |
| HMI | SIMATIC TP1200 Comfort (`HMI_BatchStation`) |
| Simulation | S7-PLCSIM and WinCC HMI simulation |
| PLC languages | LAD and SCL |
| Process execution | Cyclic interrupt OB30, 100 ms |
| Evidence period | 16–17 December 2026 |

## 3. Compilation results

| ID | Verification | Expected result | Observed result | Status |
| --- | --- | --- | --- | --- |
| BUILD-01 | Compile PLC software | Compilation completes without errors or warnings | 0 errors and 0 warnings, as confirmed by the project author | **PASS** |
| BUILD-02 | Compile HMI software | Compilation completes without errors or warnings | 0 errors and 0 warnings, as confirmed by the project author | **PASS** |

## 4. Functional test summary

`PASS` means the stated functional acceptance criterion was met during simulation, as demonstrated or confirmed during project testing. A functional pass does not imply quantitative performance qualification. `NOT VERIFIED` means that there is not sufficient recorded evidence to claim the test was completed. `OUT OF SCOPE` identifies work that cannot be established by the current simulation-only project.

| ID | Test scenario | Expected behavior | Result / evidence | Status |
| --- | --- | --- | --- | --- |
| FUNC-01 | HMI–PLC communication | HMI displays live PLC process values and operating status | Live tank volumes, mode, sequence step and process values were displayed and updated during simulation. | **PASS** |
| FUNC-02 | Recipe validation | Valid recipe is accepted; invalid parameters are rejected | Standard recipe displayed 100 L water, 30 L solution A and 20 L solution B (150 L total), with `VALID RECIPE` and `No errors`. Recipe validation and rejection behavior were exercised. | **PASS** |
| FUNC-03 | Preset recipe execution | Standard, Medium and Intensive presets can be selected and used in automatic batch operation | Automatic batch operation was demonstrated with the configured preset recipes in simulation. | **PASS** |
| FUNC-04 | Active recipe handling | Accepted batch uses its active recipe snapshot | Active recipe remained separate from editable recipe data during the demonstrated batch workflow. | **PASS** |
| FUNC-05 | Automatic dosing sequence | Ingredients are dosed in sequence to their configured setpoints | HMI displayed the water, solution A and solution B dosing steps; tank and mixer values changed during the sequence. | **PASS** |
| FUNC-06 | Mixing and temperature control | Mixer runs and heater output responds to the temperature controller | Mixer operation at the configured speed and heater output modulation were verified in simulation. The temperature reached the configured acceptance tolerance (±0.2 °C), and automatic batch execution was completed using the Standard, Medium and Intensive recipes. | **PASS** |
| FUNC-07 | Automatic product transfer | Pump and selected distribution route transfer product from TK201 to the target tank | Transfer step was displayed; P201 and the selected distribution valve showed active feedback while mixer volume decreased and the destination tank volume increased. | **PASS** |
| FUNC-08 | Automatic batch completion | Completed batch increments the batch counter | HMI displayed one completed batch after the automatic cycle. | **PASS** |
| FUNC-09 | Manual equipment control | Operator can issue permitted valve and motor commands in MANUAL mode | Manual equipment-control page and equipment status indications were exercised in simulation. | **PASS** |
| FUNC-10 | Transfer route interlock | Pump is inhibited unless a valid distribution route is confirmed | Pump activation was inhibited in the tested no-route scenario. | **PASS** |
| FUNC-11 | Manual transfer | Manual transfer moves available mixer contents without incrementing the automatic batch counter | Demonstration showed the mixer emptied, destination volume increased, and the automatic batch counter remained unchanged. | **PASS** |
| FUNC-12 | Automatic STOP and resume | STOP pauses the sequence and START resumes it when conditions permit | Stop/resume behavior was exercised in simulation. | **PASS** |
| FUNC-13 | Simulated emergency stop | Emergency-stop command generates an alarm and stops automatic sequence execution | Emergency-stop alarm was displayed; acknowledgement and explicit restart were exercised in simulation. | **PASS** |
| FUNC-14 | Production-line consumption | Enabled production lines consume material independently of batch execution | Distribution tank levels decreased while line consumption was enabled; the behavior was visible on the Production page and in logged values. | **PASS** |
| FUNC-15 | Trends and CSV logging | Process variables are recorded and can be inspected historically | Historical temperature and volume trends were displayed; CSV records with timestamps and process tag values were visible in the data log evidence. | **PASS** |
| FUNC-16 | Tank-level visualization | HMI tank values correspond to the intended PLC process tags | TK103 level tag mapping was corrected and the display was retested. | **PASS** |

**Summary:** 16 functional scenarios and 2 compilation checks met their stated acceptance criteria. Additional validation activities are listed in Section 6.

## 5. Evidence

The following screenshots are stored in the repository's `screenshots/` directory. They provide visual evidence for the corresponding simulated scenarios.

| Evidence | Screenshot | Description |
| --- | --- | --- |
| EV-01 | [01-overview.png](../screenshots/01-overview.png) | Process overview and live tank values |
| EV-02 | [02-recipes.png](../screenshots/02-recipes.png) | Recipe management and validation |
| EV-03 | [03_manual_transfer_completed.png](../screenshots/03_manual_transfer_completed.png) | Manual transfer result |
| EV-04 | [04_manual_equipment_control.png](../screenshots/04_manual_equipment_control.png) | Manual valve, pump and mixer controls |
| EV-05 | [05-automatic-mixing-heating.png](../screenshots/05-automatic-mixing-heating.png) | Automatic mixing and heating response |
| EV-06 | [06-automatic-transfer.png](../screenshots/06-automatic-transfer.png) | Automatic product transfer |
| EV-07 | [07-completed-batches.png](../screenshots/07-completed-batches.png) | Completed-batch counter and next sequence |
| EV-08 | [08-alarm-management.png](../screenshots/08-alarm-management.png) | Alarm list and simulated emergency stop |
| EV-09 | [09-process-trends.png](../screenshots/09-process-trends.png) | Historical process trends |
| EV-10 | [10-production-lines.png](../screenshots/10-production-lines.png) | Production-line supervision and consumption |
| EV-11 | [11-plc-architecture.png](../screenshots/11-plc-architecture.png) | Configured PLC–HMI network |
| EV-12 | [12-plc-programming.png](../screenshots/12-plc-programming.png) | PLC execution structure |
| EV-13 | [13-lad-programming.png](../screenshots/13-lad-programming.png) | LAD equipment-control logic |
| EV-14 | [14-scl-programming.png](../screenshots/14-scl-programming.png) | SCL batch-control logic |
| EV-15 | [15-pid-controller.png](../screenshots/15-pid-controller.png) | PID_Compact PI parameter configuration |
| EV-16 | [16-csv-data-logging.png](../screenshots/16-csv-data-logging.png) | CSV data-logging records |

## 6. Tests not fully verified

The following items must not be interpreted as validated solely because the PLC and HMI compile successfully:

- Exhaustive fault injection for every valve and motor timeout, feedback mismatch and fault-reset combination.
- Exhaustive testing of every alarm priority, acknowledgement and reset condition.
- Quantitative PID performance evaluation, including overshoot, settling time and disturbance rejection across all recipe temperatures.
- Recovery of every possible interrupted or aborted batch state.
- Restoration and execution of the archived project on a separate engineering workstation.
- Physical sensor and actuator behavior, electrical wiring, PROFINET commissioning and real process performance.

These items require additional test procedures and, where applicable, physical equipment. They are not claimed as completed in this report.

## 7. Safety and engineering limitations

The emergency-stop function shown on the HMI is a simulated PLC/HMI command. It is not a certified safety function and must not be used as a substitute for a hardwired, safety-rated emergency-stop circuit. The process simulation uses simplified flow, feedback and thermal models. No real product, sensor, actuator, motor, pump or heater performance has been validated.

The project is intended as an engineering portfolio and learning demonstration. Any adaptation to a physical plant would require a separate risk assessment, safety design, hardware engineering, commissioning and validation by qualified personnel.

## 8. Overall conclusion

The PLC and HMI projects compiled successfully with no reported errors or warnings. The principal operating scenarios—including recipe validation, automatic dosing, mixing/heating response, transfer, batch counting, manual operation, production-line consumption, alarms and historical logging—were demonstrated in the simulation environment.

The project is suitable for presentation as a simulation-based PLC–HMI portfolio project, provided its simulation scope and the outstanding validation limits are stated clearly.

