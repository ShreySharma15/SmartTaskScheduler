![Smart Task Scheduler original project banner](docs/assets/banner.svg)

# Smart Task Scheduler

Two scheduling experiments: a Python A*-style CLI and a separate browser implementation for exploring task priorities and time windows.

![Python](docs/assets/badges/python.svg) ![JavaScript](docs/assets/badges/javascript.svg)

![Genuine unchanged browser scheduler with its sample task list](docs/assets/browser-scheduler.png)

*Local static frontend capture. No Python API or optimality result is implied.*

![Smart Task Scheduler source-based architecture](docs/assets/architecture.svg)

*Diagram reflects the current source, not proposed production infrastructure.*

## Entry points and constraints

Two separate scheduling demonstrations are included: a Python CLI using an
A*-style search, and a browser interface with its own JavaScript scheduling
logic. The frontend does not call a Python API.

## Python CLI

From the repository root, with Python 3 available:

```sh
python run.py
```

Enter start/end hours such as `16` and `20`. Task input comes from
`backend/data/sample_tasks.json`. The inspected Python imports use only the
standard library, so `requirements.txt` is intentionally empty; no web server
framework is needed. The current search is experimental, and its scheduling
optimality is not established. Equal-priority heap states need functional
review; this cleanup does not change the algorithm.

## Browser demonstration

Serve only the frontend directory on loopback:

```sh
python -m http.server 5500 --bind 127.0.0.1 --directory frontend
```

Open `http://127.0.0.1:5500/`. This standalone frontend is separate from the
CLI and does not require Python backend/provider credentials.


The Python task schema includes `name`, `duration`, `priority`, `difficulty` and `deadline`; the browser interface has its own task structure and allocation logic. Despite the UI wording, optimal scheduling has not been proven. No new algorithm benchmark was run.


## Attribution and verification

Application source, dependencies, existing assets and licensing are preserved. No new build, model training, dependency installation or provider/database test is claimed by this documentation refresh. [Technology icon notices](docs/assets/badges/THIRD_PARTY_NOTICES.md). No project software licence was added.
