# xu-gangcg-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m xu_gangcg_kit.cli --help
```

```python
from xu_gangcg_kit.core import XuGangcgTool

tool = XuGangcgTool()
print(tool)
```

## Layout

```
xu_gangcg_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 xu-gangcg
