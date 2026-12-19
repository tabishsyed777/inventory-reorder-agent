# Inventory Reorder Agent

Assess stock levels and recommend reorder quantities.

The controller chooses tools in a bounded loop. It loads a case and a decision
policy, runs the assessment, and returns a JSON decision with its tool trace.
The policy code evaluates the case and the controller decides which tool to
call next. The CLI produces recommendations for human review.

## Run the example

Requires Python 3.11 or later. Run from the repository root.

```sh
python -m inventory_reorder_agent examples/case.json
```

The default controller runs locally with the Python standard library.
To try model-directed tool selection, set `OPENAI_API_KEY` in your
environment and add `--model gpt-4.1-mini`. Model mode sends the case,
policy, and tool results to OpenAI. Use sample or approved data.

## Decision rules

Multiply daily demand by lead time plus three safety days to get the reorder point. When stock reaches that point or falls below it, recommend topping up to the reorder point plus 14 days of demand. Zero demand yields a zero order quantity.

## Tests

```sh
python -m unittest discover -s tests -p 'test_unit_*.py' -v
python -m unittest discover -s tests -p 'test_integration_*.py' -v
```

Unit tests cover tool prerequisites, recovery, step limits, model response
handling, and policy decisions. Integration tests invoke the CLI in a
subprocess and check the JSON report, invalid input, and missing API key.
GitHub Actions runs both suites on Python 3.11, 3.12, and 3.13.

---

## Architecture & Repository Map

```mermaid
flowchart TD
    root["inventory-reorder-agent"]
    root --> n0["inventory_reorder_agent/ (4 files): Project file"]
    root --> n1["tests/ (3 files): Automated tests"]
    root --> n2[".github/ (1 files): GitHub Actions workflows"]
    root --> n3["examples/ (1 files): Example inputs"]
    root --> ci[".github Workflows (CI)"]
```

## Project Overview

| Attribute | Details |
| --- | --- |
| **Repository** | `inventory-reorder-agent` |
| **Status** | Active repository |
| **Files (tracked scope)** | 12 |
| **Primary Languages** | Python (7) |
| **Tests** | Included |
| **CI / Workflows** | GitHub Actions |
| **License** | Present (`LICENSE`) |

## Repository Structure

| Path | Type | Files | Purpose |
| --- | --- | ---: | --- |
| `.github/` | Directory | 1 | GitHub Actions workflows and templates |
| `examples/` | Directory | 1 | Example inputs and usage demos |
| `inventory_reorder_agent/` | Directory | 4 | Project directory |
| `tests/` | Directory | 3 | Automated test suite |
| `.gitignore` | File | 1 | Git ignore rules |
| `LICENSE` | File | 1 | License terms |
| `README.md` | File | 1 | Project documentation |

## Quick Reference Commands

| Task | Command |
| --- | --- |
| **Run tests** | `pytest` or `python3 -m unittest discover -s tests` |
