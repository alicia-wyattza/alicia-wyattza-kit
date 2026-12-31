# alicia-wyattza-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m alicia_wyattza_kit.cli --help
```

```python
from alicia_wyattza_kit.core import AliciaWyattzaTool

tool = AliciaWyattzaTool()
print(tool)
```

## Layout

```
alicia_wyattza_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 alicia-wyattza
