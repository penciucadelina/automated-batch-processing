# Automated Batch Processing System

A PLC–HMI automation project for a simulated industrial liquid dosing, mixing, heating and distribution process, developed in Siemens TIA Portal V19.

**SIMATIC S7-1500 · WinCC Comfort · LAD · SCL · PID_Compact · S7-PLCSIM**

![Process overview](screenshots/01-overview.png)

## Project overview

The system prepares liquid batches from water and two solutions according to configurable recipes, controls mixing speed and temperature, and transfers the finished product to one of three distribution tanks according to simulated production demand.

The project combines modular PLC programming, an operator HMI, process interlocks, recipe validation, closed-loop temperature control, alarm handling and historical data logging. A software process model running in the PLC makes it possible to exercise the application without physical equipment.

## Key features

- Automatic batch execution using a finite state machine (FSM).
- STOP, MANUAL and AUTOMATIC operating modes, with stop/resume and batch-abort functions.
- Recipe management, parameter validation and a separate active-recipe snapshot for each batch.
- Reusable valve and motor control blocks, equipment feedback and fault detection.
- PI temperature regulation using the Siemens `PID_Compact` technology object.
- Demand-based distribution to three independently consuming production lines.
- Six HMI screens for operation, supervision, alarms and historical trends.
- Cyclic CSV logging of eight process variables at one-second intervals.
- Simulation of tank volumes, equipment feedback, mixer speed and thermal response.

## Technologies and tools

| Component | Configuration |
| --- | --- |
| Engineering environment | Siemens TIA Portal V19 |
| PLC | SIMATIC S7-1500, CPU 1511-1 PN |
| HMI | SIMATIC TP1200 Comfort, WinCC Comfort, 1280 × 800 |
| PLC languages | Ladder Logic (LAD), Structured Control Language (SCL) |
| Communication | Configured PROFINET / Industrial Ethernet network (`PN/IE_1`) |
| Temperature controller | PID_Compact, PI structure |
| Simulation | S7-PLCSIM and WinCC HMI simulation |
| Process execution | Cyclic interrupt OB30, 100 ms |
| Historical data | WinCC CSV data logging |

## System architecture

![Configured PLC and HMI network](screenshots/11-plc-architecture.png)

The HMI exchanges commands, recipe parameters and process values with the PLC. Control logic and the simulated physical process execute in the PLC; the HMI provides the operator interface and historical logging.

```mermaid
flowchart LR
    HMI[WinCC HMI] <-->|PLC tags| PLC[S7-1500 PLC]
    PLC --> EQ[Equipment control]
    PLC --> PI[PID_Compact]
    EQ --> SIM[Process simulation]
    PI --> SIM
    SIM -->|Feedback and process values| PLC
    HMI --> CSV[CSV data log]
```

### Process equipment

| Equipment | Purpose | Capacity / rating |
| --- | --- | --- |
| TK101 / XV101 | Water storage and dosing | 500 L / 10 L/s |
| TK102 / XV102 | Solution A storage and dosing | 300 L / 5 L/s |
| TK103 / XV103 | Solution B storage and dosing | 300 L / 5 L/s |
| TK201 | Mixing tank | 200 L physical capacity; 180 L operating limit |
| M201 | Mixer motor | Up to 1,000 rpm in the model |
| EH201 | Heater | 0–100% control output |
| P201 | Transfer pump | 10 L/s nominal simulated flow |
| XV301–XV303 | Distribution valves | One selected transfer route |
| TK301–TK303 | Distribution tanks | 200 L each |

## Automatic batch sequence

```mermaid
flowchart TD
    S0[0 - Idle / evaluate demand] --> S10[10 - Dose water]
    S10 --> S20[20 - Dose solution A]
    S20 --> S30[30 - Dose solution B]
    S30 --> S40[40 - Mix and regulate temperature]
    S40 --> S50[50 - Select / confirm transfer route]
    S50 --> S60[60 - Transfer product]
    S60 --> S70[70 - Complete batch and increment counter]
    S70 --> S0
```

At the start of a batch, the controller validates the requested recipe, checks available material and destination capacity, and copies the recipe into `DB_ActiveRecipe`. Ingredients are then dosed sequentially. The mixing duration is accumulated when the mixer is running and the temperature and speed are within their configured tolerances. The product is transferred after the selected distribution route is confirmed.

A new batch can start automatically when a distribution tank requires replenishment and has sufficient space. Distribution demand is evaluated against a configurable 25% fill threshold. Line consumption continues independently of the batch sequence when the corresponding line is enabled.

| Preset recipe | Water | Solution A | Solution B | Mixing time | Speed | Temperature |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Standard | 100 L | 30 L | 20 L | 30 s | 500 rpm | 25 °C |
| Medium | 80 L | 40 L | 30 L | 45 s | 750 rpm | 30 °C |
| Intensive | 60 L | 50 L | 40 L | 60 s | 1,000 rpm | 35 °C |

![Automatic mixing and heating](screenshots/05-automatic-mixing-heating.png)

*Standard recipe: 150 L in the mixer, 500 rpm, with the heater operating under closed-loop control.*

![Automatic product transfer](screenshots/06-automatic-transfer.png)

*Transfer to TK301 through XV301 with pump P201 running. The mixer is stopped during this stage.*

## PLC software architecture

The main process logic executes in `OB_ProcessCycle [OB30]` at a configured interval of 100 ms. Its networks execute recipe validation, alarms, batch control, equipment control, PID regulation and process simulation in that order.

| Block | Language / type | Responsibility |
| --- | --- | --- |
| `OB_ProcessCycle` | LAD / OB | Cyclic execution and block orchestration |
| `FC_RecipeValidation` | SCL / FC | Recipe limits, validity and error code |
| `FB_BatchControl` | SCL / FB | FSM, operating modes, manual commands and interlocks |
| `FB_Equipment` | SCL / FB | Equipment block instances and signal mapping |
| `FB_Valve` | LAD / FB | Valve command, feedback, timeouts and fault latching |
| `FB_Motor` | LAD / FB | Motor command, feedback and fault handling |
| `FB_Alarms` | SCL / FB | Alarm and warning status words |
| `FB_Simulation` | SCL / FB | Process model and simulated equipment feedback |
| `PID_Temperature` | Technology object | Closed-loop temperature regulation |

Process values, configuration, commands, recipes, equipment states and simulation variables are separated into dedicated data blocks. Reusable valve and motor structures are defined through PLC data types (UDTs).

Selected SCL blocks are available in [`plc-source/`](plc-source/). The full TIA Portal project archive also contains the LAD blocks, data blocks, HMI and hardware configuration. The individual SCL files are provided for code review and are not a standalone executable project.

[PLC execution structure](screenshots/12-plc-programming.png) · [LAD valve logic](screenshots/13-lad-programming.png) · [SCL state machine](screenshots/14-scl-programming.png)

## HMI interface

| Screen | Purpose | Screenshot |
| --- | --- | --- |
| Overview | Process mimic, tank levels, equipment states, operating modes | [View](screenshots/01-overview.png) |
| Recipes | Recipe selection, editing, transfer and validation | [View](screenshots/02-recipes.png) |
| Manual | Individual valve, pump and mixer commands | [View](screenshots/04_manual_equipment_control.png) |
| Alarms | Active alarms, acknowledgement and simulated emergency stop | [View](screenshots/08-alarm-management.png) |
| Trends | Historical curves and live process values | [View](screenshots/09-process-trends.png) |
| Production | Independent line enable/disable, levels and batch summary | [View](screenshots/10-production-lines.png) |

![Production supervision](screenshots/10-production-lines.png)

The three production lines have nominal simulated consumption rates of 0.10, 0.15 and 0.20 L/s. Stopping batch execution does not disable this independent consumption; each line has its own enable/disable command.

## PI temperature control

The Siemens PID_Compact technology object controls the heater output using the active recipe temperature setpoint and simulated temperature feedback.

| Parameter | Value |
| --- | ---: |
| Controller structure | PI |
| Proportional gain | 10.0 |
| Integral action time | 50 s |
| Derivative action time | 0 s |
| Sampling time | 0.1 s |
| Heater output range | 0–100% |

The simulated heater is enabled only under the relevant automatic mixing conditions, with liquid present, the mixer running and no PID error. The thermal model includes heating and heat loss toward ambient temperature (20 °C). The tuning parameters are intended for this software model, not a commissioned physical plant.

[PID parameter configuration](screenshots/15-pid-controller.png)

## Alarms and process interlocks

Implemented control checks include recipe validation, available material, maximum mixer fill, transfer route confirmation, valve and motor feedback monitoring, and temperature protection. The HMI distinguishes equipment faults from process warnings and provides alarm acknowledgement and reset commands.

Manual commands are permitted when the controller is in MANUAL mode and the automatic sequence is idle. A stopped batch retains its sequence position for resumption. An abort resets the sequence without physically emptying the simulated mixing tank. Manual transfers do not increment the automatic batch counter.

**Safety scope:** The HMI emergency-stop function is a simulated control-system feature, not a safety-rated emergency-stop circuit. The project is not intended for direct deployment on a real plant.

[Alarm management screenshot](screenshots/08-alarm-management.png)

## Historical trends and data logging

![Historical trends and live process data](screenshots/09-process-trends.png)

The WinCC data log records eight process tags on a one-second logging cycle: temperature PV and SP, heater power, mixer speed, mixing tank volume and the three distribution tank volumes. The configured archive is a circular CSV log with a capacity of 10,000 records.

- [Sample process data](sample-data/process-data-log.csv)
- [CSV logging screenshot](screenshots/16-csv-data-logging.png)

The sample CSV contains data from the simulated process, not measurements from a physical installation.

## Testing and validation

The project author confirmed successful final compilation of both PLC and HMI with **0 errors and 0 warnings**. Functional tests were performed using S7-PLCSIM and WinCC HMI simulation.

| Test scenario | Result reported / observed |
| --- | --- |
| Standard, Medium and Intensive automatic recipes | Batch completion demonstrated in simulation |
| Recipe validation and active-recipe separation | Invalid recipe rejected; active recipe retained during a batch |
| Manual valve and motor operation | Commands and equipment feedback verified |
| Transfer without confirmed route | Pump activation inhibited in the tested scenario |
| Manual transfer and batch counter | Mixer emptied; automatic counter unchanged |
| Automatic stop and resume | Sequence stopped and resumed |
| Simulated emergency stop and acknowledgement | Alarm generated; automatic sequence stopped; explicit restart tested |
| Production line consumption | Independent consumption observed in simulation |
| Historical trends and CSV logging | Recorded values and trends confirmed |
| Tank level visualization | TK103 tag mapping corrected and retested |

[Manual transfer result](screenshots/03_manual_transfer_completed.png) · [Completed automatic batch](screenshots/07-completed-batches.png)

**Validation limits:** Tests cover the principal functional scenarios; exhaustive fault injection, every alarm/reset combination, hardware commissioning, safety certification and restoration of the packaged archive on a separate installation have not been independently verified. Simulated equipment feedback and process dynamics are simplified models.

## Supporting documentation

- [System Architecture](documentation/system-architecture.md) — PLC–HMI architecture, software blocks, data organization and execution structure.
- [Process Description](documentation/process-description.md) — equipment, recipes, automatic sequence, operating modes and simulation model.
- [Testing and Validation Report](documentation/testing-report.md) — compilation results, demonstrated scenarios, evidence and validation limits.

## Repository structure

```text
automated-batch-processing/
├── README.md
├── screenshots/              # 16 HMI and engineering screenshots
├── plc-source/               # Selected exported SCL blocks
├── sample-data/
│   └── process-data-log.csv
├── tia-project/
│   └── Automated_Batch_Processing.zap19
└── documentation/
    ├── system-architecture.md
    ├── process-description.md
    └── testing-report.md
```

## Getting started

### Requirements

- Siemens TIA Portal V19 with compatible STEP 7 and WinCC Comfort engineering components.
- Compatible S7-PLCSIM and HMI simulation components.
- Appropriate Siemens software licenses where required.

### Run the simulation

1. Download [`Automated_Batch_Processing.zap19`](tia-project/Automated_Batch_Processing.zap19).
2. In TIA Portal V19, retrieve the project archive into a new local folder.
3. Compile the PLC and HMI, checking the compilation results.
4. Start PLC simulation and download the configured CPU program to PLCSIM. Set the simulated CPU to RUN.
5. Start HMI simulation and verify the connection and live process values.
6. Select a valid recipe in **Recipes** and transfer it to the PLC if necessary.
7. On **Overview**, select AUTO and press START. A batch begins when material, recipe and distribution demand conditions are satisfied.
8. Monitor the process through Overview, Trends, Production and Alarms.

For a clean demonstration, start with the configured initial process values and an idle sequence. The HMI data log uses a configured storage path; the local simulation environment may require a corresponding writable folder. Runtime-created recipe records and historical logs may need to be recreated or copied separately.

## Project scope

Independent engineering portfolio project focused on PLC programming, HMI development, process control and simulation-based testing. Siemens software and product names belong to their respective owners. The included archive requires the appropriate engineering software and does not include Siemens installers or licenses.
