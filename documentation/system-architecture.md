# System Architecture

[Back to project overview](../README.md)

## 1. Scope and engineering environment

The Automated Batch Processing System is a simulation-based PLC–HMI application for liquid dosing, mixing, temperature regulation and distribution. The PLC executes both the controller and a simplified physical process model. No real sensors, actuators or safety circuits are connected during the demonstration.

| Item | Configuration |
| --- | --- |
| Engineering software | Siemens TIA Portal V19 |
| PLC | SIMATIC S7-1500, CPU 1511-1 PN (`PLC_BatchStation`) |
| HMI | TP1200 Comfort (`HMI_BatchStation`), 1280 × 800 |
| Configured network | PROFINET / Industrial Ethernet, `PN/IE_1` |
| Languages | LAD and SCL |
| Execution interval | OB30, 100 ms |
| Runtime environment | S7-PLCSIM and WinCC HMI simulation |

![Configured PLC–HMI network](../screenshots/11-plc-architecture.png)

## 2. Functional architecture

```mermaid
flowchart LR
    HMI[WinCC HMI] -->|Commands and requested recipe| CTRL[PLC control logic]
    CTRL -->|Commands| EQ[Valve and motor FBs]
    CTRL -->|Active recipe and enable conditions| PID[PID_Compact]
    EQ -->|Actuator commands| SIM[Process model]
    PID -->|Heater output| SIM
    SIM -->|Feedback and process values| CTRL
    SIM -->|Equipment feedback| EQ
    SIM -->|Temperature PV| PID
    CTRL -->|Status and alarms| HMI
    SIM -->|Process values| HMI
    HMI --> LOG[CSV archive]
```

The HMI operates through PLC tags. The PLC determines equipment permissions and automatic sequence transitions; HMI commands do not directly replace these control conditions. Equipment feedback is produced by the software model rather than external sensors.

## 3. PLC execution structure

The process is scheduled in `OB_ProcessCycle [OB30]`, a cyclic interrupt configured for 100 ms. The main OB1 is not used for the process sequence. The configured call order is:

| Network | Block | Function |
| --- | --- | --- |
| 1 | FC_RecipeValidation [FC1] | Validate the requested recipe and calculate its total volume. |
| 2 | FB_Alarms [FB6] | Evaluate faults and warnings and update alarm words. |
| 3 | FB_BatchControl [FB5] | Evaluate operating mode, sequence, permissions and equipment requests. |
| 4 | FB_Equipment [FB3] | Execute reusable valve and motor instances. |
| 5 | PID_Compact / PID_Temperature [DB12] | Compute temperature control output. |
| 6 | FB_Simulation [FB4] | Update simulated equipment feedback, volumes, speed and temperature. |

Since simulation runs last, updated feedback is available to preceding blocks on the following OB30 invocation. The cyclic call order must be considered when interpreting online values.

![PLC block structure](../screenshots/12-plc-programming.png)

## 4. Modular software

| Block | Language | Responsibility |
| --- | --- | --- |
| `FB_Valve [FB1]` | LAD | Command authorization, position feedback consistency, opening/closing timeouts, fault latch and reset. |
| `FB_Motor [FB2]` | LAD | Run authorization, feedback monitoring and motor fault handling. |
| `FB_Equipment [FB3]` | SCL | Maps equipment structures to individual FB instances for six valves and two motors. |
| `FB_Simulation [FB4]` | SCL | Simulates the process and equipment feedback. |
| `FB_BatchControl [FB5]` | SCL | Operating modes, automatic FSM, manual commands and process interlocks. |
| `FB_Alarms [FB6]` | SCL | Fault and warning words, overtemperature supervision. |
| `FC_RecipeValidation [FC1]` | SCL | Validates ingredient quantities, total volume, mixing time, speed and temperature. |

[Selected SCL source files](../plc-source/) are provided for code review. The LAD blocks, instance DBs, UDTs, HMI and hardware configuration are available in the [TIA Portal archive](../tia-project/Automated_Batch_Processing.zap19). The selected exports alone do not constitute an import-ready standalone project.

![Example of reusable valve logic](../screenshots/13-lad-programming.png)

## 5. Data organization

| Global DB | Role |
| --- | --- |
| `DB_Recipe [DB1]` | Editable recipe parameters requested by the operator. |
| `DB_Process [DB2]` | Tank volumes, dosed quantities, transfer volume, temperature and mixer speed. |
| `DB_Config [DB3]` | Capacities, nominal flows, consumption rates, operating limits and demand threshold. |
| `DB_RecipeStatus [DB4]` | Recipe validity, error code and requested total volume. |
| `DB_Equipment [DB5]` | Valve and motor requests, permissions, commands, feedback and fault states. |
| `DB_Simulation [DB7]` | Line enable flags, mixer speed command, PID signals and heater power. |
| `DB_Control [DB8]` | Operating mode, operator commands, FSM step, target tank and batch counter. |
| `DB_ActiveRecipe [DB9]` | Recipe snapshot used by the current automatic batch. |
| `DB_Alarms [DB13]` | Fault word, warning word and overtemperature latch. |

The project also contains instance data blocks for equipment, batch control, simulation and alarms. `UDT_Valve` and `UDT_Motor` standardize the equipment interfaces. Separating requested and active recipes prevents an operator's recipe edit from changing the parameters of an already accepted automatic batch.

## 6. HMI interfaces

| Screen | Function |
| --- | --- |
| [Overview](../screenshots/01-overview.png) | Process mimic, live values, operating modes and automatic controls. |
| [Recipes](../screenshots/02-recipes.png) | Recipe management, transfer to PLC, active recipe and validation. |
| [Manual](../screenshots/04_manual_equipment_control.png) | Manual valve and motor commands; batch abort. |
| [Alarms](../screenshots/08-alarm-management.png) | Alarm list, acknowledgement, reset and simulated E-stop. |
| [Trends](../screenshots/09-process-trends.png) | Historical curves and live process information. |
| [Production](../screenshots/10-production-lines.png) | Independent line consumption controls and batch summary. |

The design exposes operator commands and requested recipe parameters separately from process feedback and active-recipe values. The HMI shows confirmed equipment states from the simulated feedback logic rather than merely the color of a command button.

## 7. Temperature control and logging

`PID_Temperature` uses PID_Compact with a PI structure: proportional gain 10, integral time 50 s, derivative time 0 s, and sampling time 0.1 s. The controller acts on a simulated heater with an output range of 0–100%. The HMI PID mode indication represents the requested manual/automatic selection, not an independently monitored internal controller mode.

WinCC logs eight variables at a one-second interval in a circular CSV archive configured for 10,000 records. The storage path is `\Storage Card SD\Logs`; the simulation environment requires an appropriate writable destination. See [sample data](../sample-data/process-data-log.csv) and [CSV evidence](../screenshots/16-csv-data-logging.png).

## 8. Engineering limitations

This architecture is intended for demonstration and learning. The process model assumes immediate simulated actuator feedback, simplified liquid flow and thermal dynamics. PLC access and simulator-oriented PID settings are not a production commissioning configuration. The E-stop is a standard PLC/HMI simulation command, not a certified safety function. Physical I/O, network commissioning, hardware safety validation, cybersecurity hardening and exhaustive fault testing remain outside the demonstrated scope.

For operation and process details, see [Process Description](process-description.md).
