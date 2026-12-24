# Smart Application Lifecycle Manager (SALM)
[▶ Open Dashboard (start the server first)](http://127.0.0.1:8000)

An Operating Systems course project that monitors running processes, classifies how they use resources, recommends a lifecycle action, and can suspend or resume processes safely.

**Pipeline:** Monitor → Understand → Decide → Manage

## Features

- Live CPU, memory, status and idle-time tracking with `psutil`
- Resource score (0–100), classification and a recommended action with a reason
- Manual suspend and resume through a REST API
- Protection for critical system processes
- Optional automatic suspension (off by default, allowlist only)
- Parent-child process relationship graph data
- Deadlock detection demo using a wait-for graph
- Windows Wait Chain Traversal (WCT) inspection module

## Project structure

| File | Purpose |
|---|---|
| `webapp.py` | FastAPI server and API endpoints |
| `main.py` | Console monitor |
| `activity_tracker.py` | Tracks how long each process has been idle |
| `resource_analyzer.py` | Calculates the resource score |
| `classifier.py` | Classifies processes |
| `decision_engine.py` | Chooses the recommended action |
| `lifecycle_controller.py` | Suspend, resume and terminate functions |
| `process_protection.py` | Blocks actions on critical processes |
| `automation_manager.py` | Background automatic suspend and resume |
| `deadlock_detector.py` | Cycle detection (DFS) on sample data |
| `windows_wait_monitor.py` | Windows WCT scan |
| `static/` | Web dashboard files |
| `test_*.py` | Demo and test scripts |
| `main_backup.py` | Earlier version of the console monitor |

## Installation

Requires Python 3.8 or later.

```bash
git clone https://github.com/sharmaaensh015-hash/SALM.git
cd SALM
pip install psutil fastapi uvicorn pydantic
```

## Usage

```bash
uvicorn webapp:app --port 8000
```

Open http://127.0.0.1:8000. The API has no authentication, so keep it on localhost.

Console monitor:

```bash
python main.py
```

Deadlock demo:

```bash
python deadlock_detector.py
```

## How decisions are made

| Condition (checked in order) | Classification |
|---|---|
| CPU > 50% | HIGH USAGE |
| Idle > 60 s and memory > 200 MB | IDLE RESOURCE CONSUMER |
| CPU < 5% | LOW ACTIVITY |
| Otherwise | ACTIVE |

## Limitations

- Idle time is estimated from CPU usage, not from user interaction.
- The deadlock demo uses sample data.
- The WCT module works only on Windows.

## Team

- Anshika
- Aachman Dwivedi
- Harsh Kumar
