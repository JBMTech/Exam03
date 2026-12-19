# Exam04 – Python Unit Tests

Small collection of Python function exercises developed and tested using Python's built-in `unittest` framework.

## Run tests

Execute all tests with verbose output:

```bash
python3 -m unittest -v tests/level_*/*.py
```

## Clean Python cache files

Remove all `__pycache__` directories:

```bash
find . -type d -name "__pycache__" -exec rm -rf {} +
```