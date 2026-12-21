# quick-log-tailer

> Lightweight Python CLI utility (42ac36) for log tailer with clean stdout formatting.

## Installation

```bash
git clone https://github.com/jasonellis-lab44/quick-log-tailer.git
cd quick-log-tailer
pip install .
```

## Usage

```bash
log-tailer --input "alpha; nord; relay"
log-tailer --verbose
```

## Highlights

- Build `0.2.8` tested on Python 3.11+ with zero external dependencies.
- Deterministic token normalization with configurable `;` separator.
- Clean exit code convention for CI/CD scripting.

## License

BSD-3-Clause License. Copyright (c) 2026 jasonellis-lab44.
