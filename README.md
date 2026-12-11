# EcoSched — Energy-Aware Data Center Scheduling

**AMS 560 — Big Data**  
**Stony Brook University**

EcoSched is a trace-driven data center scheduling and research platform that evaluates energy-efficient workload placement, CPU and memory resource balancing, dynamic server consolidation, and task-group-aware scheduling.

The project combines an event-driven simulator, authentic Alibaba production workloads, SPECpower energy models, scheduling algorithms, experimental analysis, Apache Kafka streaming, and an interactive Streamlit dashboard.

## 1. Repository and Frozen Version

| Property | Details |
|---|---|
| Repository | https://github.com/ai-calypse/Ecoshed |
| Branch | `main` |
| Frozen implementation commit | `0bd0c633148afa1da67b7838a7f63799350244e3` |
| Project status | D1–D6 implemented |
| Course | AMS 560 — Big Data |
| Institution | Stony Brook University |

**Frozen implementation:**  
https://github.com/ai-calypse/Ecoshed/tree/0bd0c633148afa1da67b7838a7f63799350244e3

The frozen commit includes the integrated simulator, scheduling policies, experimental results, same-job placement extension, Kafka streaming infrastructure, dashboard, research figures, academic tables, automated tests, and final documentation.

To reproduce the exact implementation and its recorded verification results:

```bash
git clone https://github.com/ai-calypse/Ecoshed.git
cd Ecoshed
git checkout --detach 0bd0c633148afa1da67b7838a7f63799350244e3
```

Subsequent README documentation updates do not change the frozen experimental implementation.

## 2. Research Gap, Objectives and Contributions

### 2.1 Research Gap

Traditional CPU-oriented energy-aware scheduling considers incremental server power consumption when assigning workloads. Although memory capacity is enforced, CPU–memory resource balance is not explicitly included in its placement objective.

Improving resource balance does not necessarily reduce energy consumption. Distributing tasks across more servers can prevent those servers from entering low-power sleep states.

EcoSched investigates this relationship through controlled trace-driven experiments.

### 2.2 Project Objectives

- Implement reproducible workload preparation using authentic Alibaba cluster traces.
- Develop an event-driven simulator supporting CPU and memory constraints, migration, consolidation, sleep and wake-up behavior.
- Evaluate CPU-oriented and CPU/memory-aware scheduling against existing baselines.
- Identify the causes of energy and performance differences.
- Investigate task-group-aware placement as an additional energy-saving mechanism.
- Provide reproducible research artifacts and an interactive workload-streaming demonstration.

### 2.3 Main Contributions

1. **Controlled CPU/memory placement ablation:** isolates the effect of resource-aware placement while preserving workload, simulator, overload detection, migration selection and power-model settings.

2. **Same-job placement extension:** uses task-group membership as a prediction-free signal for grouping related tasks that tend to complete around similar times, improving server consolidation without introducing new tuning parameters.

3. **Integrated research and streaming platform:** combines validated experimental artifacts, interactive visualizations, authentic Kafka workload replay, event-level verification and reproducible academic outputs.

## 3. System Architecture and Execution Path

EcoSched consists of two independent execution paths:

- Offline scheduling simulation and research analysis.
- Live workload arrival streaming and monitoring.

### 3.1 Complete Architecture

```mermaid
flowchart TD
    A[Alibaba Cluster Trace v2017] --> B[Raw Archive Extraction]
    B --> C[Data Cleaning and Deterministic Sampling]
    C --> D[Independent Data Validation]
    D --> E[Validated Workload Package]

    E --> F[Event-Driven Simulator]
    G[SPECpower Energy Models] --> F
    H[Scheduling Policies] --> F

    F --> I[Experimental Results]
    I --> J[Baseline Comparison]
    I --> K[D5 Research Analysis]
    K --> L[Same-Job Placement Extension]

    J --> M[Research Artifact Adapter]
    K --> M
    M --> N[Offline Streamlit Dashboard]
    M --> O[Publication Figures and Tables]

    E --> P[Kafka Producer]
    P --> Q[Apache Kafka Broker]
    Q --> R[Kafka Consumer]
    R --> S[SQLite Persistence]
    S --> T[Live Replay Dashboard]

    O --> U[Final Academic Report and Presentation]
```

### 3.2 Offline Simulation Execution Path

The offline research pipeline follows these stages:

1. Extract original Alibaba CSV files from the raw archive.
2. Filter valid task groups and completed first-attempt instance records.
3. Preserve original CPU requests, memory requests, task multiplicity and individual observed runtimes.
4. Construct a fixed 64-host pool and deterministic workload samples.
5. Independently validate the prepared inputs against their source records.
6. Execute scheduling policies using identical simulator configurations.
7. Calculate modeled energy, waiting time, migration and resource-pressure metrics.
8. Compare scheduling policies and analyze their trade-offs.
9. Generate validated research tables, figures and dashboard visualizations.

### 3.3 Live Kafka Execution Path

```mermaid
flowchart LR
    A[Validated Alibaba Workload] --> B[Python Producer]
    B --> C[Kafka Topic]
    C --> D[Python Consumer]
    D --> E[SQLite WAL Database]
    E --> F[Streamlit Dashboard]
    G[External Replay Controller] --> B
    G --> D
    D -. Offset Commit After Persistence .-> C
```

The producer publishes authentic workload arrival events in deterministic order.

Apache Kafka transports events through a single-partition topic. The consumer validates each event, detects duplicates and persists records in SQLite before committing Kafka offsets.

The external replay controller manages worker lifecycle independently of Streamlit. Browser refreshes and navigation therefore do not interrupt an active replay.

The dashboard displays actual publication counts, distinct consumed instances, throughput, offered CPU and memory demand, consumer lag and verification status.

**The Kafka pipeline replays workload arrivals. It does not execute scheduling algorithms or calculate live server energy consumption.** Scheduling results are generated separately by the offline simulator.

## 4. Implementation and Source Code Walkthrough

### 4.1 Repository Structure

```text
Ecoshed/
├── YAKSH_Task/
├── BRAVE_Task/
├── ROHAN_Task/
├── RUSHI_Task/
│   ├── reports/
│   ├── same_job/
│   └── tests/
├── RAW_Alibaba/
├── BASELINE_Comparison/
├── ecosched/
├── ENERGY_Study/
├── POLICY_Improvement/
├── ARNAV_Task/
│   ├── analysis/
│   ├── workload/
│   ├── kafka/
│   ├── dashboard/
│   ├── publication/
│   ├── documentation/
│   ├── figures/
│   ├── reports/
│   ├── final/
│   ├── scripts/
│   ├── config/
│   ├── tests/
│   ├── docker-compose.yml
│   ├── requirements.txt
│   └── QUICKSTART.md
├── docs/
├── tests/
├── .github/workflows/
└── README.md
```

### 4.2 Core Source Code

| Source | Implementation |
|---|---|
| [`RAW_Alibaba/extract.py`](RAW_Alibaba/extract.py) | Extracts raw Alibaba CSV files and records archive fingerprints. |
| [`RAW_Alibaba/prepare.py`](RAW_Alibaba/prepare.py) | Filters records, constructs workloads and selects the deterministic host pool. |
| [`RAW_Alibaba/verify_data.py`](RAW_Alibaba/verify_data.py) | Independently checks prepared records against original trace data. |
| [`RAW_Alibaba/data.py`](RAW_Alibaba/data.py) | Loads verified hosts and iterates authentic task instances. |
| [`ecosched/engine.py`](ecosched/engine.py) | Implements event-driven scheduling, admission, completion, migration and server-state transitions. |
| [`ecosched/models.py`](ecosched/models.py) | Defines simulator configurations and workload/host data structures. |
| [`ecosched/power.py`](ecosched/power.py) | Implements SPECpower-based power estimation and interpolation. |
| [`ROHAN_Task/policies.py`](ROHAN_Task/policies.py) | Implements scheduling algorithms and the shared LR-MMT controller. |
| [`RAW_Alibaba/run.py`](RAW_Alibaba/run.py) | Executes trace-driven scheduling experiments. |
| [`BASELINE_Comparison/`](BASELINE_Comparison/) | Contains the frozen four-policy research comparison. |
| [`RUSHI_Task/accounting.py`](RUSHI_Task/accounting.py) | Decomposes modeled energy into server-state and load-dependent components. |
| [`RUSHI_Task/observer.py`](RUSHI_Task/observer.py) | Records placement decisions and resource-skew outcomes. |
| [`RUSHI_Task/same_job/policy.py`](RUSHI_Task/same_job/policy.py) | Implements the same-job placement extension. |
| [`RUSHI_Task/same_job/run.py`](RUSHI_Task/same_job/run.py) | Evaluates the two same-job variants and their parent policies. |
| [`ARNAV_Task/analysis/artifacts.py`](ARNAV_Task/analysis/artifacts.py) | Loads and reconciles verified research artifacts. |
| [`ARNAV_Task/analysis/metrics.py`](ARNAV_Task/analysis/metrics.py) | Standardizes metrics, units and relative energy calculations. |
| [`ARNAV_Task/workload/source.py`](ARNAV_Task/workload/source.py) | Provides validated workload arrival events for streaming. |
| [`ARNAV_Task/kafka/producer.py`](ARNAV_Task/kafka/producer.py) | Publishes ordered events with acknowledgements and configurable replay timing. |
| [`ARNAV_Task/kafka/consumer.py`](ARNAV_Task/kafka/consumer.py) | Consumes, validates and persists Kafka events before committing offsets. |
| [`ARNAV_Task/kafka/state.py`](ARNAV_Task/kafka/state.py) | Stores session metrics, event identities, demand and verification information. |
| [`ARNAV_Task/kafka/controller.py`](ARNAV_Task/kafka/controller.py) | Manages producer and consumer execution, cancellation and session lifecycle. |
| [`ARNAV_Task/dashboard/app.py`](ARNAV_Task/dashboard/app.py) | Entry point for the eight-page Streamlit application. |
| [`ARNAV_Task/publication/build.py`](ARNAV_Task/publication/build.py) | Generates publication-ready figures, tables and architecture diagrams. |
| [`ARNAV_Task/documentation/`](ARNAV_Task/documentation/) | Generates the final academic report and presentation. |

### 4.3 Scheduling Algorithms

| Algorithm | Description |
|---|---|
| First Fit | Selects the first feasible server according to the baseline host ordering. |
| Best Fit | Prefers feasible powered-on hosts with the highest post-placement CPU utilization. |
| LR-MMT | Uses Local Regression for CPU overload prediction, Minimum Migration Time for migration selection and incremental power for placement. |
| Memory-Aware LR-MMT | Extends LR-MMT placement with a CPU/memory imbalance penalty. |
| LR-MMT + Same Job | Adds task-group affinity to the CPU-oriented LR-MMT policy. |
| Memory-Aware LR-MMT + Same Job | Combines memory-aware placement with task-group affinity. |

First Fit and Best Fit serve as additional comparison baselines.

The frozen proposal comparison contains four policies. The same-job extension is evaluated separately without modifying the original comparison or its results.

### 4.4 CPU/Memory-Aware Placement

The original LR-MMT policy minimizes normalized incremental power:

```text
CPU Score = (Power_after - Power_before)
            / max(1, Power_full - Power_idle)
```

The memory-aware variant adds a resource imbalance penalty:

```text
Memory-Aware Score = CPU Score
                     + 0.25 × |CPU_fraction - Memory_fraction|
```

Both policies enforce identical physical CPU and memory capacity constraints.

The memory-aware score can favor emptier hosts with better resource balance. Although this reduces resource pressure, it can keep more servers powered on and increase total energy consumption.

### 4.5 Same-Job Placement Extension

The same-job rule prioritizes a host when:

1. The host is already running work.
2. The host contains tasks belonging to the incoming task's group according to the policy's placement records.
3. The host has sufficient capacity and remains below the existing overload guard after placement.

If no eligible host exists, the algorithm uses the original parent policy.

The implementation extends the original placement score using lexicographic ordering:

```python
def _score(self, request, host):
    original = super()._score(request, host)

    if not self.same_job:
        return original

    return (
        0 if self.next_to_job(request, host) else 1,
        *original
    )
```

Source: [`RUSHI_Task/same_job/policy.py`](RUSHI_Task/same_job/policy.py)

The rule uses `task_group_id`, rather than the broader `job_id`, to identify related instances.

The existing LR overload detector, MMT migration selector, cooldowns and underload controller are preserved. The rule does not require future task durations or introduce additional tuning parameters.

The motivation comes from the observed Alibaba workload:

| Task relationship | Median finish-time gap | Finish within 60 seconds |
|---|---:|---:|
| Same task group | 2 seconds | 96.3% |
| Different task groups released within five minutes | 47 seconds | 57.5% |

These observations motivate the rule but are not provided to the scheduler as future information.

See the [same-job design](RUSHI_Task/same_job/DESIGN.md) and [experimental results](RUSHI_Task/same_job/reports/REPORT.md).

## 5. Environment and Dependencies

### 5.1 Tested Environment

| Component | Version or configuration |
|---|---|
| Python | 3.12.15 |
| Core simulator | Python 3.10+; standard library |
| Streamlit | 1.67.0 |
| Plotly | 7.2.0 |
| Pandas | 3.1.1 |
| Apache Kafka | 4.4.0 |
| Kafka Python client | kafka-python 3.0.13 |
| Database | SQLite with WAL |
| Matplotlib | 3.11.2 |
| NumPy | 2.5.5 |
| pypdf | 7.2.0 |
| Pillow | 13.0.0 |
| ReportLab | 5.1.2 |
| python-docx | 1.2.0 |
| python-pptx | 1.0.2 |
| PyMuPDF | 1.27.2 |
| Container orchestration | Docker Compose v2 |
| Tested D6 host | Apple Silicon M5 MacBook Air, 24 GB RAM |
| Presentation rendering | Microsoft PowerPoint 16.115.2 |

The simulated 64-host cluster is distinct from the laptop used to execute the research software.

### 5.2 Dependency Installation

From the repository root:

```bash
python3.12 -m venv ARNAV_Task/.runtime/venv

source ARNAV_Task/.runtime/venv/bin/activate

python -m pip install --upgrade pip
python -m pip install -r ARNAV_Task/requirements.txt

python -m pip check
```

For a smaller dashboard and replay environment:

```bash
python -m pip install -r ARNAV_Task/requirements-runtime.txt
```

For additional development and CI checks:

```bash
python -m pip install -r ARNAV_Task/requirements-dev.txt
```

Dependency groups:

- [Runtime dependencies](ARNAV_Task/requirements-runtime.txt)
- [Publication dependencies](ARNAV_Task/requirements-publication.txt)
- [Document dependencies](ARNAV_Task/requirements-documents.txt)
- [Development dependencies](ARNAV_Task/requirements-dev.txt)

Docker is only required for actual Kafka replay and broker integration tests.

Raw Alibaba inputs are not required for the offline dashboard.

### 5.3 Kafka Configuration

| Parameter | Value |
|---|---|
| Broker | Apache Kafka 4.4.0 |
| Coordination | KRaft |
| Brokers | 1 |
| Partitions | 1 |
| Replication factor | 1 |
| Endpoint | 127.0.0.1:19092 |
| JVM heap | 256–512 MiB |
| Container memory limit | 1,536 MiB |
| Container CPU limit | 2 CPUs |
| Delivery semantics | At least once with idempotent persistence |

The official Kafka image is pinned to:

```text
apache/kafka:4.4.0@sha256:833b867a9585a141da455dc2b57431c65cbccb27f11c91f694444cca9f777e0f
```

Default execution was verified on ARM64.

An AMD64 Compose override is available at
[`ARNAV_Task/config/compose.amd64.yml`](ARNAV_Task/config/compose.amd64.yml).

See [`docker-compose.yml`](ARNAV_Task/docker-compose.yml) for the complete configuration.

## 6. Reproduction Procedure

All commands below should be executed from the repository root unless otherwise specified.

Use the frozen implementation commit in Section 1 for exact manifest verification.

### 6.1 Dataset Acquisition

Dataset: Alibaba Cluster Trace v2017.

Official source:

https://github.com/alibaba/clusterdata/tree/master/cluster-trace-v2017

Project archive:

https://github.com/ai-calypse/Ecoshed/releases/tag/data-v1.0.0

The active experimental pipeline uses independently prepared Alibaba raw records, not the historical prepared workload handoff.

| Task groups | Individual instances |
|---:|---:|
| 250 | 16,534 |
| 1,000 | 68,457 |
| 4,000 | 378,285 |

All workloads share a fixed 64-host pool.

The deterministic sampling seed is `2026`.

Allow approximately 5 GB of disk space for archive restoration, extraction, preparation and validation, or 7 GB for repeated preparation.

Download the official project archive:

```bash
mkdir -p ARNAV_Task/.runtime/downloads

curl --fail --location --continue-at - \
  https://github.com/ai-calypse/Ecoshed/releases/download/data-v1.0.0/trace_201708.tgz \
  --output ARNAV_Task/.runtime/downloads/trace_201708.tgz
```

Restore and verify the active-study inputs:

```bash
python -m ARNAV_Task.scripts.restore_inputs \
  --archive ARNAV_Task/.runtime/downloads/trace_201708.tgz \
  --workspace ARNAV_Task/.runtime/raw_rebuild \
  --repeat
```

Verify all replay workloads:

```bash
python -m ARNAV_Task.workload.prepare_replay --all
```

Preview actual replay events:

```bash
python -m ARNAV_Task.workload.prepare_replay \
  --size 250 --preview 2
```

Both known compressed archive variants have different SHA-256 values:

| Archive | SHA-256 |
|---|---|
| Original active-study archive | `b7efe9dc9caa75352de41b9ac34b329602cde3414fd7cab87c1d21a9a9871d66` |
| Released legacy archive | `02c1fbc412fccc03b748c05ec18fc30fd93c0bc383eea47ac21146c4aa2235df` |

Independent restoration verified that both archives reproduce the same six raw CSV fingerprints and all five active prepared-file fingerprints.

Different compressed checksums are not treated as identical archive identities.

### 6.2 Experimental Configuration

| Parameter | Value |
|---|---|
| Trace window | 12 hours |
| Simulated hosts | 64 |
| Workload sizes | 250, 1,000, 4,000 task groups |
| Sampling seed | 2026 |
| Arrival sampling bins | 900 seconds |
| Idle timeout | 60 seconds |
| Sleep power | 5 W |
| Wake-up latency | 10 seconds |
| Control interval | 300 seconds |
| Overload fallback threshold | 90% |
| Underload threshold | 30% |
| LR history length | 10 samples |
| LR safety factor | 1.2 |
| Memory balance weight | 0.25 |
| Migration bandwidth | 125 MB/s |
| Migration cooldown | 600 seconds |
| Normalized memory conversion | 64 GiB per unit |

The simulator uses three measured SPECpower curves:

- HPE DL360 Gen9
- Huawei RH2288H V3
- QuantaGrid D51B-2U

Each power curve is evaluated separately.

Configuration sources:

- [`RAW_Alibaba/config.json`](RAW_Alibaba/config.json)
- [`ROHAN_Task/config/default.json`](ROHAN_Task/config/default.json)
- [`ecosched/power_curves.json`](ecosched/power_curves.json)

### 6.3 Reproduce the Frozen Research Results

The original proposal comparison contains:

```text
4 scheduling policies
× 3 workload sizes
× 3 SPECpower curves
= 36 active experimental outcomes
```

The primary comparison contains nine matched conditions.

Validate the existing committed results:

```bash
python -m ARNAV_Task.analysis.validate_artifacts \
  --output ARNAV_Task/.runtime/numerical_validation.json
```

Generate the consolidated research data:

```bash
python -m ARNAV_Task.analysis.build \
  --output ARNAV_Task/.runtime/rebuild/analysis
```

The original 54-run raw experiment collection is preserved in
[`RAW_Alibaba/reports/`](RAW_Alibaba/reports/).

The active four-policy comparison is available in
[`BASELINE_Comparison/reports/`](BASELINE_Comparison/reports/).

The original raw simulation and comparison commands are documented in
[`RAW_Alibaba/README.md`](RAW_Alibaba/README.md).

These historical runners perform stricter manifest checks and may reject execution because of the unresolved historical metadata references described in Section 10.

The D6 numerical validation and export commands provide a verified way to inspect and reproduce the committed research outputs without rewriting historical hashes or rerunning the scheduler matrix.

### 6.4 Reproduce D5 and Same-Job Analysis

The D5 mechanism analysis and same-job extension have separate recorded results.

Regenerate their analysis from existing committed evidence in a disposable checkout:

```bash
python -m RUSHI_Task.analyze
python -m RUSHI_Task.same_job.analyze
```

The same-job experiment comprises:

```text
2 original LR-MMT policies
+ 2 corresponding same-job variants
= 4 evaluated policies

4 policies × 3 sizes × 3 curves
= 36 runs
```

The 18 original-policy reruns reproduced the committed baseline summaries field for field.

To prepare the inputs required by the original D5 runners, first complete Section 6.1, then copy the verified CSV files into their expected input directory:

```bash
cp ARNAV_Task/.runtime/raw_rebuild/prepared/*.csv \
   RAW_Alibaba/prepared/
```

Preserve the committed manifest.

The original experiment commands are:

```bash
python -m RUSHI_Task.rerun
python -m RUSHI_Task.same_job.run
```

Existing matching recorded runs may be reused or skipped by the runners. These commands do not by themselves establish a fresh independent reproduction of every simulation.

See the [D5 README](RUSHI_Task/README.md) and [same-job design](RUSHI_Task/same_job/DESIGN.md) for detailed methodology.

### 6.5 Launch the Interactive Dashboard

```bash
python -m streamlit run ARNAV_Task/dashboard/app.py
```

Open:

http://localhost:8501

The dashboard contains eight pages:

1. Research Overview
2. Scheduler Comparison
3. Energy Analysis
4. Performance Analysis
5. Resource Skew
6. Research Findings
7. Reproducibility
8. Live Workload Replay

The seven offline research pages display the frozen four-policy study and D5 mechanism analysis without requiring Kafka or restored raw inputs.

The same-job extension results are available separately in the D5 extension reports.

### 6.6 Start Kafka and Replay Authentic Workloads

First complete the input restoration in Section 6.1.

Start the Kafka broker:

```bash
docker compose -f ARNAV_Task/docker-compose.yml up -d --wait
```

Initialize and verify the topic:

```bash
python -m ARNAV_Task.kafka.admin --ensure-topic
python -m ARNAV_Task.kafka.admin --status
```

Start a complete workload replay:

```bash
python -m ARNAV_Task.kafka.controller start \
  --size 250 --speed fast
```

Verify every persisted replay event:

```bash
python -m ARNAV_Task.scripts.verify_replay \
  --replay-id latest
```

Supported replay speeds:

```text
60x, 120x, 300x, 600x, fast
```

Start a timed background replay:

```bash
python -m ARNAV_Task.kafka.controller start \
  --size 250 --speed 600 --background
```

Inspect the replay:

```bash
python -m ARNAV_Task.kafka.controller status
python -m ARNAV_Task.kafka.controller list
```

Alternatively, use the Live Workload Replay dashboard:

http://localhost:8501/live_replay

Select 250 task groups and 600x replay speed, then press Start.

Expected complete result:

```text
16,534 distinct instances
250 task groups
0 invalid messages
0 sequence gaps
Complete event-level verification passed
```

Stop an active replay and shut down the broker:

```bash
python -m ARNAV_Task.kafka.controller stop

docker compose -f ARNAV_Task/docker-compose.yml down
```

The Docker volume remains persistent after normal shutdown.

### 6.7 Reproduce Research Figures and Tables

Generate publication-ready artifacts:

```bash
python -m ARNAV_Task.publication.build \
  --all \
  --output-root ARNAV_Task/.runtime/rebuild/publication
```

Individual publication sections:

```bash
python -m ARNAV_Task.publication.build \
  --section research

python -m ARNAV_Task.publication.build \
  --section streaming

python -m ARNAV_Task.publication.build \
  --section architecture --section tables
```

Validate existing publication artifacts:

```bash
python -m ARNAV_Task.publication.build --validate
```

The recorded complete publication package contains:

- 15 research figures.
- 4 streaming figures.
- 4 architecture diagrams.
- 22 academic tables.

Figure formats include PDF, SVG, 300-DPI PNG and plotted-data JSON.

Table formats include CSV, Markdown and LaTeX.

Optional historical streaming observations may be unavailable in a fresh environment. In that case, the corresponding S04 figure is explicitly omitted rather than generated using artificial data.

### 6.8 Figure and Table Traceability

| Research output | Source |
|---|---|
| Primary energy comparisons | `BASELINE_Comparison/reports/proposal_pairs.csv` |
| All-policy experimental results | `BASELINE_Comparison/reports/summaries.json` |
| Energy decomposition | `RUSHI_Task/reports/pair_energy_gap.csv` |
| Placement decisions | `RUSHI_Task/reports/placement_decisions.csv` |
| Resource-skew outcomes | `RUSHI_Task/reports/outcomes_by_task_type.csv` |
| Same-job extension | `RUSHI_Task/same_job/reports/REPORT.md` |
| Kafka transport measurements | `ARNAV_Task/reports/phase4_verification.json` |
| Browser-driven replay results | `ARNAV_Task/reports/phase5_verification.json` |
| Final verification | `ARNAV_Task/reports/phase8_verification.json` |

Publication manifests provide exact source references, source hashes, metric definitions, output fingerprints and generation configurations.

- [Figure manifest](ARNAV_Task/reports/publication/figure_manifest.json)
- [Table manifest](ARNAV_Task/reports/publication/table_manifest.json)
- [Figure and table captions](ARNAV_Task/reports/publication/captions.md)
- [Publication figures](ARNAV_Task/figures/)
- [Academic tables](ARNAV_Task/reports/publication/tables/)

### 6.9 Rebuild Academic Deliverables

```bash
python -m ARNAV_Task.documentation.build_report \
  --output ARNAV_Task/.runtime/rebuild/report

python -m ARNAV_Task.documentation.build_presentation \
  --output ARNAV_Task/.runtime/rebuild/presentation
```

The Python-based report builder does not require LaTeX.

Native presentation PDF rendering requires a supported Office rendering environment. The existing rendered presentation PDF is included in the repository.

## 7. Experimental Results and Research Findings

### 7.1 Original CPU/Memory-Aware Placement

The original proposed policy reduces modeled energy consumption in four of nine primary conditions.

However, it consumes approximately 10.96–14.56% more energy at the largest workload.

D5 analysis identifies the primary cause: the memory imbalance penalty distributes work across more powered-on servers.

Approximately 88% of the largest-workload excess energy is explained by additional powered-on time while servers execute work.

The memory-aware approach improves waiting time, fragmentation and reservation pressure in the largest workload, but does not achieve consistent energy savings.

### 7.2 Same-Job Placement Results

| Comparison | Energy wins | Total energy change |
|---|---:|---:|
| LR-MMT + Same Job vs LR-MMT | 9/9 | -1.02% |
| Memory-Aware + Same Job vs Memory-Aware LR-MMT | 9/9 | -8.69% |
| Memory-Aware + Same Job vs First Fit | 6/9 | +1.34% |
| Memory-Aware + Same Job vs LR-MMT | 7/9 | -0.03% |
| LR-MMT + Same Job vs First Fit | 0/9 | +0.33% |
| Memory-Aware + Same Job vs LR-MMT + Same Job | 6/9 | +1.00% |

Negative energy change indicates reduced consumption.

Total energy change is calculated using summed energy over the matched experiment conditions, not the arithmetic average of percentage changes.

The memory-aware same-job variant achieves the lowest energy among the six compared policies in all six small and medium workload conditions.

First Fit remains the lowest-energy algorithm in the three largest workload conditions.

One large Huawei experiment exceeds the predefined reservation-pressure increase limit by 0.11 percentage points when compared with the original memory-aware policy. This limitation is preserved in the reported results.

### 7.3 Largest-Workload Improvement

Descriptive averages across the three SPECpower conditions:

| Metric | Memory-Aware LR-MMT | Memory-Aware + Same Job |
|---|---:|---:|
| Modeled energy | 39.120 kWh | 34.763 kWh |
| Mean waiting time | 54.50 s | 55.54 s |
| Reservation pressure | 14.07% | 15.09% |
| Migration count | 7,152 | 5,087 |
| Mean powered-on servers | 32.56 | 25.29 |

The extension substantially reduces modeled energy, migration count and powered-on servers, while introducing a small waiting-time and resource-pressure trade-off.

The original largest-workload energy penalty relative to plain LR-MMT falls from approximately 13.24% to 0.63%.

These results demonstrate workload-dependent improvement rather than universal superiority over all existing baselines.

### 7.4 Kafka Replay Performance

Recorded local fast-mode replay results:

| Workload groups | Verified instances | Session duration | Instances/sec |
|---:|---:|---:|---:|
| 250 | 16,534 | 3.934 s | 4,202.60 |
| 1,000 | 68,457 | 11.393 s | 6,008.79 |
| 4,000 | 378,285 | 54.600 s | 6,928.26 |

All three workloads completed event-level verification with zero invalid events and sequence gaps.

The three workload replays represent 463,276 verified instance events in total. The workload subsets overlap; this count is not a count of globally distinct source instances.

The final browser-driven 250-group replay at 600x completed all 16,534 distinct instances in 73.322 seconds.

Duplicate-delivery testing processed 33,068 accepted deliveries while retaining exactly 16,534 distinct instances.

These are local streaming transport measurements, not scheduler performance benchmarks or evidence of energy savings.

## 8. Verification and Testing

### 8.1 Final Verification Results

| Verification category | Result |
|---|---|
| Ordinary D6 tests | 242 passed |
| Teammate tests | 84 passed |
| Real Kafka integration tests in final QA | 8 passed |
| Total distinct final QA passes | 334 |
| Complete test catalog | 336 |
| Active experimental outcomes | 36 |
| Primary comparisons | 9 |
| Numerical validation groups | 39 passed |
| Raw CSV fingerprints | 6/6 matched |
| Prepared CSV fingerprints | 5/5 matched |
| Dashboard pages | 8 verified |
| Fresh-clone installation | Passed |
| Offline operation without Kafka/raw inputs | Passed |

Two previously successful large-workload Kafka integration tests were deliberately not repeated during final release-candidate verification. Their earlier successful verification receipts remain preserved.

The final QA count therefore represents 334 executed and passing tests, rather than claiming all 336 cataloged tests were rerun.

### 8.2 Run the Tests

Run ordinary D6 tests:

```bash
python -B -m unittest discover \
  -s ARNAV_Task/tests -v
```

Run simulator tests:

```bash
python -B -m unittest discover -s tests -v
```

Run scheduling tests:

```bash
python -B -m unittest discover \
  -s ROHAN_Task/tests -v
```

Run raw-data pipeline tests:

```bash
python -B -m unittest discover \
  -s RAW_Alibaba/tests -v
```

Run D5 and same-job tests:

```bash
python -B -m unittest discover \
  -s RUSHI_Task/tests -v
```

Run historical data-preparation tests:

```bash
python -B -m unittest discover \
  -s YAKSH_Task/scripts -p 'test_*.py' -v
```

Run the complete offline QA workflow:

```bash
python -m pip install -r ARNAV_Task/requirements-dev.txt

python -m ARNAV_Task.scripts.final_qa
```

Check the frozen release manifest:

```bash
python -m ARNAV_Task.scripts.release_candidate \
  --check-manifest
```

Run actual Kafka integration tests after restoring the inputs and starting the broker:

```bash
ECOSCHED_KAFKA_INTEGRATION=1 \
python -B -m unittest \
  ARNAV_Task.tests.test_kafka_integration -v
```

### 8.3 Event-Level Replay Verification

The replay verifier checks:

- Original instance identities.
- Task-group identities and multiplicity.
- Original arrival timestamps.
- CPU and memory resource requests.
- Sequence ordering.
- Manifest identity.
- Missing events.
- Invalid events.
- Conflicting duplicates.
- Complete publication and consumption status.

SQLite uniqueness constraints prevent duplicate deliveries from inflating distinct-instance counts.

Kafka offsets are committed only after successful database persistence.

The implementation provides at-least-once delivery with idempotent persistence, not distributed exactly-once delivery.

### 8.4 Continuous Integration

The repository includes five GitHub Actions validation workflows covering:

- Prepared data validation.
- Simulator validation.
- Scheduling policy validation.
- Energy-first study validation.
- D6 final-package validation.

All five workflows passed on the frozen merged implementation commit specified in Section 1.

[GitHub Actions](https://github.com/ai-calypse/Ecoshed/actions)

[D6 validation workflow](.github/workflows/validate-final-package.yml)

The offline D6 CI workflow validates committed research artifacts, dependencies, ordinary tests, publication builds, document builds, syntax and configured type checks.

Real Kafka integration tests are executed separately in an environment with Docker and verified workload inputs.

### 8.5 Verification Reports

- [Phase 3 — Dataset restoration](ARNAV_Task/reports/phase3_verification.md)
- [Phase 4 — Kafka verification](ARNAV_Task/reports/phase4_verification.md)
- [Phase 5 — Dashboard integration](ARNAV_Task/reports/phase5_verification.md)
- [Phase 6 — Publication artifacts](ARNAV_Task/reports/phase6_verification.md)
- [Phase 7 — Academic deliverables](ARNAV_Task/reports/phase7_verification.md)
- [Phase 8 — Final QA](ARNAV_Task/reports/phase8_verification.md)
- [Artifact validation](ARNAV_Task/reports/artifact_validation.json)
- [Provenance reconciliation](ARNAV_Task/reports/provenance_reconciliation.md)
- [Release-candidate manifest](ARNAV_Task/final/release_candidate_manifest.json)

Phase verification reports are preserved historical development receipts. Their recorded branch, staging and CI status describes the time of their creation, rather than the current merged repository status.

## 9. Team Contributions and Ownership

The following responsibilities reflect the completed implementation.

| Team Member | Deliverable | Individual Contributions | Primary Source Code |
|---|---|---|---|
| **Arnav Desai** | D6 — Final Integrated Package | Research artifact integration, dataset recovery and independent verification, eight-page Streamlit dashboard, Apache Kafka streaming pipeline, producer/consumer architecture, SQLite persistence, replay controller, automated testing, publication figures and tables, final documentation, Docker and CI integration. | `ARNAV_Task/` |
| **Brave Desai** | D2, D4 — Simulator and Experimental Evaluation | Event-driven simulator, SPECpower energy modeling, server-state transitions, active raw Alibaba preparation pipeline, experimental execution and baseline comparison integration. | `BRAVE_Task/`, `ecosched/`, `RAW_Alibaba/`, `BASELINE_Comparison/` |
| **Rohan Rane** | D3 — Scheduling Algorithms | First Fit and Best Fit baselines, LR-MMT implementation, CPU/memory-aware placement, overload detection, migration selection and consolidation mechanisms. | `ROHAN_Task/` |
| **Rushi Jhala** | D5 — Research Analysis and Algorithm Extension | Energy-gap decomposition, placement-score analysis, resource-skew evaluation, mechanism analysis, same-job placement algorithm, experimental validation and interpretation. | `RUSHI_Task/` |
| **Yaksh Gandhi** | D1 — Workload Preparation | Original historical workload package, Alibaba data preprocessing, deterministic sampling, data-quality verification and simulator handoff. | `YAKSH_Task/` |

Implementation ownership is distinguished from Git commit authorship because some teammate modules were integrated through shared commits.

All six original proposal deliverables have been implemented.

## 10. Reproducibility Limitations and Threats to Validity

EcoSched preserves both successful and adverse experimental findings.

The following limitations remain:

- Experiments use one 12-hour Alibaba production trace.
- Workload samples overlap and are not independent statistical replications.
- SPECpower curves estimate modeled whole-server energy rather than Alibaba's measured electricity consumption.
- Requested CPU and memory resources are modeled instead of continuous measured utilization.
- Background online workload, failed task execution and DAG dependencies are not fully replayed.
- Sleep, wake-up and migration parameters are explicit simulation assumptions.
- Reservation pressure is a modeled overload/SLA proxy, not a measured application SLA violation.
- Same-job placement membership records may become stale between controller ticks.
- Same-job experiments use the same workload conditions that motivated the extension; independent unseen-trace evaluation is future work.
- Kafka uses one local broker and does not establish distributed high availability.

### Historical Provenance

Three historical metadata references remain unresolved:

| Reference | Status |
|---|---|
| Prepared manifest checksum | Unresolved |
| Raw summary checksum | Unresolved |
| Archive audit checksum | Unresolved |

The raw source-member hashes, prepared-file hashes and numerical research results have been independently verified.

However, exact prepared-input equivalence does not establish complete historical metadata lineage.

Strict historical validation is therefore expected to return exit code 1:

```bash
python -m ARNAV_Task.analysis.validate_artifacts \
  --strict \
  --output ARNAV_Task/.runtime/strict_validation.json
```

The project does not claim complete end-to-end historical simulation reproduction.

The full original scheduler matrix was not rerun during D6.

## 11. Final Deliverables

### Research Documentation

- [Original project proposal](docs/EcoSched_Proposal.pdf)
- [Active raw-data research report](RAW_Alibaba/REPORT.md)
- [Original four-policy comparison](BASELINE_Comparison/reports/REPORT.md)
- [D5 research analysis](RUSHI_Task/reports/REPORT.md)
- [Same-job extension report](RUSHI_Task/same_job/reports/REPORT.md)
- [Same-job algorithm design](RUSHI_Task/same_job/DESIGN.md)

### Final Academic Package

- [Integrated report — PDF](ARNAV_Task/final/report/EcoSched_Final_Report.pdf)
- [Editable report — DOCX](ARNAV_Task/final/report/EcoSched_Final_Report.docx)
- [Extended presentation — PowerPoint](ARNAV_Task/final/presentation/EcoSched_Final_Presentation.pptx)
- [Extended presentation — PDF](ARNAV_Task/final/presentation/EcoSched_Final_Presentation.pdf)
- [Speaker notes](ARNAV_Task/final/presentation/speaker_notes.md)
- [Demonstration runbook](ARNAV_Task/final/demo/demo_runbook.md)
- [Publication figures](ARNAV_Task/figures/)
- [Academic tables](ARNAV_Task/reports/publication/tables/)
- [Submission checklist](ARNAV_Task/final/SUBMISSION_CHECKLIST.md)

The repository's extended academic report and presentation are preserved as supporting documents. Course-specific submission versions may be distributed separately.

### Execution Documentation

- [Fresh-clone quick-start guide](ARNAV_Task/QUICKSTART.md)
- [Complete D6 implementation guide](ARNAV_Task/README.md)
- [Active Alibaba preparation guide](RAW_Alibaba/README.md)
- [Simulator documentation](BRAVE_Task/README.md)
- [Scheduling policy documentation](ROHAN_Task/README.md)
- [Research analysis documentation](RUSHI_Task/README.md)
- [Historical workload handoff](YAKSH_Task/README.md)

## 12. Conclusion and Future Work

EcoSched demonstrates that CPU/memory resource balancing alone does not necessarily produce energy-efficient scheduling.

The original memory-aware LR-MMT policy improves resource balance but increases energy consumption at heavier workloads because additional servers remain powered on.

The same-job extension addresses this mechanism by prioritizing related tasks on eligible busy servers.

It reduces modeled energy by 1.02% for CPU-oriented LR-MMT and 8.69% for memory-aware LR-MMT, with energy reductions in all nine matched comparisons against each respective parent policy.

The project also delivers an integrated research dashboard, authentic workload-streaming infrastructure, event-level verification and reproducible publication artifacts.

Future work includes independent workload traces, larger experimental environments, more detailed power models, improved task-group tracking and evaluation of alternative energy-performance optimization strategies.

## 13. References

1. Alibaba Cluster Trace Program, v2017.  
   https://github.com/alibaba/clusterdata/tree/master/cluster-trace-v2017

2. Standard Performance Evaluation Corporation, SPECpower_ssj2008.  
   https://www.spec.org/power_ssj2008/results/

3. Beloglazov, A. and Buyya, R. (2012). Optimal Online Deterministic Algorithms and Adaptive Heuristics for Energy and Performance Efficient Dynamic Consolidation of Virtual Machines in Cloud Data Centers. Concurrency and Computation: Practice and Experience.

4. Grandl, R., Ananthanarayanan, G., Kandula, S., Rao, S. and Akella, A. (2014). Multi-Resource Packing for Cluster Schedulers. ACM SIGCOMM.

5. Apache Kafka Documentation.  
   https://kafka.apache.org/documentation/

6. Streamlit Documentation.  
   https://docs.streamlit.io/

7. Docker Documentation.  
   https://docs.docker.com/

8. SQLite Write-Ahead Logging.  
   https://sqlite.org/wal.html

---

**EcoSched | AMS 560 Big Data | Stony Brook University**

Developed by Arnav Desai, Brave Desai, Rohan Rane, Rushi Jhala and Yaksh Gandhi.
