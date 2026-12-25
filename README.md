# ryanpaulxafh-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m ryanpaulxafh_kit.cli --help
```

```python
from ryanpaulxafh_kit.core import RyanpaulxafhTool

tool = RyanpaulxafhTool()
print(tool)
```

## Layout

```
ryanpaulxafh_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 ryanpaulxafh
