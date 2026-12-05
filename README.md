# SmartTaskScheduler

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
