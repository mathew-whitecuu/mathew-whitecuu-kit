# mathew-whitecuu-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m mathew_whitecuu_kit.cli --help
```

```python
from mathew_whitecuu_kit.core import MathewWhitecuuTool

tool = MathewWhitecuuTool()
print(tool)
```

## Layout

```
mathew_whitecuu_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 mathew-whitecuu
