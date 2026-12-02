# Camoufox Build Tester

Runs integration tests directly against a Camoufox binary before packaging.

To test against unreleased driver code, install it into `.venv/` first from a
[camoucore](https://github.com/CamouBrowser/camoucore) checkout
(`pip install -e <camoucore>/python`); `run_tests.sh` keeps it and
installs this repository's `camoufox` wrapper on top without dependencies.

## Prerequisites

- Python 3.10+ (what the `camoufox` driver requires)
- Node.js (for building the TypeScript checks bundle via `esbuild`)

## Setup

```bash
# Install npm deps (once — needed to build the checks bundle)
npm install

# Install Python deps
pip install -r requirements.txt   # the camoufox driver from PyPI, unless one is installed
```

## Usage

```bash
python scripts/run_tests.py <binary_path> [options]
```

**Example:**
```bash
python scripts/run_tests.py /path/to/camoufox-bin/camoufox
```

`./run_tests.sh <binary_path> [options]` does the setup for you: it installs the
npm dependencies and creates `.venv/` with the `camoufox` driver on first
run, then calls `run_tests.py`. It forwards every option below except `--json`.

In CI the suite runs through `python3 -m ci.run_build_tester --binary <path>`
from the repository root (see [`ci/README.md`](../../../ci/README.md)).

## Options

```
  binary_path           Path to the Camoufox (Firefox) binary
  --profile-count N     Number of profiles to test (1-8, default: 8)
  --secret KEY          HMAC signing key for certificate
  --save-cert PATH      Save certificate text to a file
  --no-cert             Skip certificate generation
  --json PATH           Write the full machine-readable result tree to PATH
```

## What It Tests

The suite runs eight profiles across browser-context and browser-wide configuration.

A profile's grade is the share of its checks that pass: **A** 95% or more,
**B** 85%, **C** 75%, otherwise **F** (`scripts/grading.py`, shared with the
service tests).

## How It Differs from the Service Tests

| | Build Tester | Service Tests |
|---|---|---|
| Entry point | Raw binary path | `pip install camoufox` |
| Configuration | Test harness | `AsyncNewContext` API |
| Global mode | Yes (`CAMOU_CONFIG` env var) | No |
| Match validation | Yes (checks injected values match page) | No |
| Proxy support | No | Yes |
| Profile count | 8 (6 per-context + 2 global) | 6 (per-context only) |

## The Checks Bundle

`scripts/checks-bundle.js` is a compiled artifact built from the TypeScript sources in `src/`. A run rebuilds it whenever it is missing or older than any of them, so an edited check always takes effect.

Source files:
- `src/lib/checks/index.ts` — entry point
- `src/lib/checks/core.ts` — core browser checks
- `src/lib/checks/extended.ts` — canvas, WebGL, fonts, audio, etc.
- `src/lib/checks/workers.ts` — worker thread consistency
- `src/lib/checks/collectors.ts` — browser test measurements
