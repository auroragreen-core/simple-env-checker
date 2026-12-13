# simple-env-checker

> Lightweight Python CLI utility (29b080) for env checker with clean stdout formatting.

## Installation

```bash
git clone https://github.com/auroragreen-core/simple-env-checker.git
cd simple-env-checker
pip install .
```

## Usage

```bash
env-checker --input "echo, cobalt, ledger"
env-checker --verbose
```

## Highlights

- Build `0.8.6` tested on Python 3.9+ with zero external dependencies.
- Deterministic token normalization with configurable `,` separator.
- Clean exit code convention for CI/CD scripting.

## License

BSD-3-Clause License. Copyright (c) 2026 auroragreen-core.
