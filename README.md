# CI with GitHub Actions – Demo

Home assignment for the DevOps Experts course: Continuous Integration with GitHub Actions.

## Files
- `main.py` - a simple `add(a, b)` function
- `test_main.py` - 2 `unittest` tests for `add()` (positive and negative numbers)
- `.github/workflows/` - one workflow per task

Tests were run locally before CI:
```bash
python3 -m unittest -v   # Ran 2 tests ... OK
```

## Workflows

**Task 1 - Basic workflow** (`task1-hello.yaml`)
Runs on every push to `main`, checks out the code and prints `Hello, CI with GitHub Actions!`.

**Task 2 - Running tests** (`task2-tests.yaml`)
On every push to `main`: checks out the code, sets up Python 3.9 (`actions/setup-python@v4`), upgrades pip and runs `python -m unittest -v`. No `requirements.txt` is needed, because `unittest` is part of Python.

**Task 3 - Cron scheduling** (`task3-cron.yaml`)
Runs daily at midnight UTC (`0 0 * * *`) and prints `Scheduled build completed successfully!`. I added `workflow_dispatch` to run it manually for testing.

**Task 4 - Matrix builds** (`task4-matrix.yaml`)
The Task 2 workflow with a matrix: the tests run in parallel on Python 3.7, 3.8, 3.9 and 3.10. `fail-fast: false` lets all versions finish even if one fails. I kept it as a separate file, so Task 2 stays as it was.

All workflows ran successfully (see the Actions tab). 

## Issues & fixes

**Task 2 failed: "The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04"**
`ubuntu-latest` now points to Ubuntu 26.04, and there is no Python 3.9 build for it. Fix: pinned the runner to `ubuntu-22.04` (also used in Task 4).

**Warning: "Node.js 20 is deprecated"**
`actions/checkout@v3` and `actions/setup-python@v4` are older action versions. It is only a warning; I kept the versions from the assignment hints.

## Takeaways
- `latest` can change without notice. Pinning versions (runner, Python) keeps CI stable.
- Running the tests locally first separates code problems from workflow problems.
- A `schedule` workflow does not run on push; `workflow_dispatch` makes it possible to test it right away.