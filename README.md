# susanna-brooksmvpc-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m susanna_brooksmvpc_kit.cli --help
```

```python
from susanna_brooksmvpc_kit.core import SusannaBrooksmvpcTool

tool = SusannaBrooksmvpcTool()
print(tool)
```

## Layout

```
susanna_brooksmvpc_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 susanna-brooksmvpc
