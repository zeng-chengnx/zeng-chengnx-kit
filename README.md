# zeng-chengnx-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m zeng_chengnx_kit.cli --help
```

```python
from zeng_chengnx_kit.core import ZengChengnxTool

tool = ZengChengnxTool()
print(tool)
```

## Layout

```
zeng_chengnx_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 zeng-chengnx
