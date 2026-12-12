# EFJSP-WDPM Dataset

This repository contains the dataset used in the paper

> **Embedding physics-informed degradation prognosis into dispatching: Heterogeneous graph reinforcement learning for joint energy-efficient scheduling and multi-level predictive maintenance in flexible job shops**

The dataset contains 36 scheduling instances prepared from production and equipment records collected at a manufacturing plant in China. The instances support the study of energy-efficient flexible job-shop scheduling with wear degradation and predictive maintenance (EFJSP-WDPM), with makespan and total energy consumption as the scheduling objectives.

## Dataset organization

The 36 JSON files cover 12 job-machine configurations and three processing-load classes. Each directory contains one file for each load class. Directory names follow `Jxxx_Myy`, and filenames follow `WS-Jxxx-Myy-L.json`, `WS-Jxxx-Myy-M.json`, or `WS-Jxxx-Myy-H.json`, where `xxx` is the number of jobs and `yy` is the number of machines.

For example, `J010_M05/WS-J010-M05-L.json` contains a light-load instance with 10 jobs and 5 machines. The corresponding `paper_case_id` is `S01-L`.

| Paper configuration | Directory | Jobs | Machines | Collection date |
| --- | --- | ---: | ---: | --- |
| S01 | `J010_M05` | 10 | 5 | 2025-10-21 |
| S02 | `J010_M10` | 10 | 10 | 2025-10-21 |
| S03 | `J010_M20` | 10 | 20 | 2025-10-21 |
| S04 | `J020_M05` | 20 | 5 | 2025-10-21 |
| S05 | `J020_M10` | 20 | 10 | 2025-10-21 |
| S06 | `J020_M20` | 20 | 20 | 2025-10-21 |
| S07 | `J030_M05` | 30 | 5 | 2025-10-21 |
| S08 | `J030_M10` | 30 | 10 | 2025-10-21 |
| S09 | `J030_M20` | 30 | 20 | 2025-10-21 |
| S10 | `J050_M05` | 50 | 5 | 2025-10-22 |
| S11 | `J050_M10` | 50 | 10 | 2025-10-22 |
| S12 | `J050_M20` | 50 | 20 | 2025-10-22 |

The suffix `L`, `M`, or `H` identifies the processing-load class. The collection date listed for each configuration applies to all three files.

| Code | Name |
| --- | --- |
| `L` | `light` |
| `M` | `medium` |
| `H` | `heavy` |

The JSON records specify the operation sequence, eligible machines, candidate processing conditions, and initial machine states for each instance.

## Field descriptions

### Instance metadata

| Field | Type | Description |
| --- | --- | --- |
| `instance_id` | string | Instance identifier matching the filename without the `.json` extension. |
| `paper_case_id` | string | Case identifier used in the paper, such as `S01-L`. |
| `collection_date` | string | Recorded collection date in `YYYY-MM-DD` format. |
| `size.jobs` | integer | Number of jobs. |
| `size.machines` | integer | Number of machines. |
| `size.operations` | integer | Total number of operations across all jobs. |
| `size.eligible_assignments` | integer | Total number of eligible operation-machine combinations, counted across all `alternatives` arrays. |
| `load_class.code` | string | Processing-load class, specified as `L`, `M`, or `H`. |
| `load_class.name` | string | Processing-load class name, specified as `light`, `medium`, or `heavy`. |
| `units` | object | Unit labels for the numerical fields. |
| `machines` | array | Machine parameters and initial states. |
| `operations` | array | Operation records with eligible-machine alternatives. |

### Machine records

Each entry in `machines` contains the following fields.

| Field | Type | Unit | Description |
| --- | --- | --- | --- |
| `machine_id` | integer | - | Machine identifier within the instance, starting at `0`. |
| `processing_power` | number | kW | Machine-level reference processing power used in the scheduling model. |
| `idle_power` | number | kW | Machine idle power. |
| `initial_temperature` | number | degrees Celsius | Machine temperature at the start of the scheduling horizon. |
| `initial_wear` | number | dimensionless | Equivalent machine wear at the start of the scheduling horizon. |

### Operation records

Each entry in `operations` contains the following fields.

| Field | Type | Description |
| --- | --- | --- |
| `job_id` | integer | Job identifier within the instance, starting at `0`. |
| `operation_id` | integer | Operation index within the job, starting at `0` for each job. |
| `alternatives` | array | Eligible machines and the corresponding processing parameters for the operation. |

The pair `(job_id, operation_id)` identifies an operation. Operations within the same job follow increasing `operation_id`, and each operation is assigned to one machine listed in `alternatives`. Machine and job identifiers are local to each instance.

### Candidate processing alternatives

Each entry in an operation's `alternatives` array describes one eligible operation-machine combination.

| Field | Type | Unit | Description |
| --- | --- | --- | --- |
| `machine_id` | integer | - | Identifier of the eligible machine, matching an entry in `machines`. |
| `nominal_duration` | number | h | Nominal processing duration on the candidate machine, excluding maintenance and stochastic processing-time extensions. |
| `load` | number | dimensionless | Equivalent processing load of the operation on the candidate machine under the specified processing conditions. |
| `processing_power` | number | kW | Equivalent processing power for the operation-machine combination, used to calculate processing energy over the realized processing duration. |

The `processing_power` field in `machines` stores a machine reference value. The `processing_power` field in `alternatives` stores the power associated with a specific candidate assignment. Energy evaluation uses the candidate value for the selected assignment.

### Units

The `units` object records `h` for nominal duration, `kW` for processing and idle power, and `degC` for initial temperature. The value `1` denotes a dimensionless quantity and is used for initial wear and processing load. Multiplying processing power in kW by processing duration in hours gives processing energy in kWh.

## Loading an instance

The files can be read with Python's standard `json` module. The following example assumes that the working directory is the repository root.

```python
import json
from pathlib import Path

path = Path("J010_M05/WS-J010-M05-L.json")
instance = json.loads(path.read_text(encoding="utf-8"))

print(instance["paper_case_id"])
print(instance["collection_date"])
print(instance["size"])

first_operation = instance["operations"][0]
print(first_operation["alternatives"])
```
