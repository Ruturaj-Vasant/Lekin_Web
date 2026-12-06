# LEKIN Lab (schedulekin.com)

A browser workbench for scheduling research. You build a scheduling problem, run classic or custom algorithms, edit the schedule by dragging it, and watch the metrics update. Everything runs in the browser, with no server.

**Live:** [schedulekin.com](https://schedulekin.com/)

LEKIN is Prof. Michael Pinedo's scheduling system (NYU Stern). As his research assistant, I built this web workbench and [`lekinpy`](https://github.com/mpinedo170/Lekin_Python), the Python library it runs on, which lives in his official repository.

## What it does

- **Problem editor:** jobs, operations, workcenters and machines, with release times, due dates and weights.
- **Algorithms:** FCFS, SPT, EDD, WSPT and Johnson's rule (flow shops only). The UI shows each algorithm's limits before it runs and never implies support the library doesn't have.
- **Interactive Gantt chart:** drag-and-drop editing. 7 metrics recalculate live: makespan C_max, maximum tardiness T_max, number of tardy jobs ΣU_j, ΣC_j, ΣT_j, ΣwC_j and ΣwT_j.
- **Algorithm comparison:** run several algorithms on the same problem and compare their metrics side by side.
- **Algorithm Studio:** write your own `schedule(system, parameters, context)` function in Python and run it on the current problem. See [docs/CUSTOM_PYTHON_ALGORITHMS.md](docs/CUSTOM_PYTHON_ALGORITHMS.md).
- **Import and export:** LEKIN and JSON files, saved locally in the browser. Includes 7 problems from Pinedo's *Scheduling: Theory, Algorithms, and Systems* ([examples/pinedo](examples/pinedo)).

## How it works

```
Browser UI (TypeScript, React)
   │  problem JSON
   ▼
Web Worker ── Pyodide (CPython compiled to WebAssembly)
                 └── lekinpy wheel, checked against a pinned SHA-256 before loading
   │  schedule + metrics
   ▼
Gantt chart and metrics panel
```

Python runs inside a Web Worker, so scheduling never blocks the UI. The lekinpy wheel is shipped with the app and verified against a pinned checksum before Pyodide installs it.

## Performance

I measured browser capacity end to end: real file import, validation, all four dispatching rules through the Pyodide worker, and Gantt rendering. The runs used headless Chromium on Apple Silicon. Full method: [docs/BROWSER_CAPACITY.md](docs/BROWSER_CAPACITY.md).

| Jobs | Operations | Machines | Import and first render | Warm reschedule and Gantt update |
| ---: | ---: | ---: | ---: | ---: |
| 25 | 100 | 20 | 53 ms | 49–54 ms |
| 50 | 250 | 30 | 85 ms | 76–96 ms |
| 80 | 400 | 40 | 189 ms | 118–141 ms |
| 100 | 500 | 50 | 316 ms | 167–178 ms |

The app's size limits (500 operations, 100 jobs, 50 machines) come from these measurements, with headroom for slower devices.

## Tests

- **Unit tests (Vitest):** scheduling, metrics, validation and import/export.
- **End-to-end tests (Playwright):** the real UI flows.
- **Capacity benchmark:** `npm run benchmark:browser`.

## Run it locally

Requires Node.js 22.13 or newer.

```bash
npm install
npm run dev          # development server
npm run test:unit    # unit tests
npm run test:e2e     # end-to-end tests
```

The GitHub Pages workflow builds a static export served at schedulekin.com.

## Docs

- [PRODUCT_SPEC.md](PRODUCT_SPEC.md): product and design specification
- [docs/BROWSER_CAPACITY.md](docs/BROWSER_CAPACITY.md): capacity limits and benchmark
- [docs/CUSTOM_PYTHON_ALGORITHMS.md](docs/CUSTOM_PYTHON_ALGORITHMS.md): writing custom algorithms
