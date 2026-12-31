# zhao-yankebz-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m zhao_yankebz_kit.cli --help
```

```python
from zhao_yankebz_kit.core import ZhaoYankebzTool

tool = ZhaoYankebzTool()
print(tool)
```

## Layout

```
zhao_yankebz_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 zhao-yankebz
