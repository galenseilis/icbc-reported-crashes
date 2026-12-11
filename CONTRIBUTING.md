# Contributing to icbc-reported-crashes

Thanks for taking the time to contribute.

## Development setup

Requires Python 3.14+ and [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/galenseilis/icbc-reported-crashes.git
cd icbc-reported-crashes
uv sync
```

## Before opening a pull request

```bash
uv run python -m compileall -q src
uv run python -c "import icbc_reported_crashes.catalogue"
```

- Keep a pull request to one logical change.
- Add or update tests for behaviour changes; the new test should fail without
  your change.
- Update the documentation when you change public behaviour.
- Describe the problem and the fix in the pull request body, and link the issue
  it closes.

## Reporting bugs

Use the bug report template and include a small reproducer, the icbc-reported-crashes
version, and your Python version. Questions and design ideas are welcome in the
issue tracker.
