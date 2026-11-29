# Task 1: Tower placement (max-min diversity)

Keep `m = N - K` of `N` towers so that the smallest pairwise distance `Q` is as large as possible.
We compare random search, greedy, local search, simulated annealing, a genetic algorithm and
hybrids (RS/SA/GA followed by local search).

## Files

```
main.ipynb            all code: algorithms, tuning, tests, plots
Description.pdf       task description
data/                 instances (*.data)
results/
  experiments.pkl     tuning results (grid search)
  report.pkl          hybrid tuning, test runs, baselines, environment
  long_budget.pkl     top-3 methods, 5000 vs 50 000 evaluations, 30 seeds
  summary.csv         test results per instance and method
  figures/            all plots used in the report
  submission/         best solution per instance (validated)
```

## Environment

Python 3.10 with `numpy`, `pandas` and `matplotlib`. We used the conda env `data-science`:
Python 3.10.19, NumPy 2.2.6, pandas 2.3.3, matplotlib 3.10.8.

```
conda create -n data-science python=3.10 numpy pandas matplotlib ipykernel
```

Run the notebook from the `task-1` folder (paths like `data/...` and `results/...` are relative).

## Running

**Full run.** Run all cells from top to bottom. On our laptop this takes about 35 minutes:
about 22 min of grid search, 2 min for hybrids and test, and 7 min for the larger budget.

**Reuse saved results (a few minutes).** Run all cells from top to bottom, but skip these four:

| Cell starts with | What it does |
|---|---|
| `def select_best_configs` | runs the whole grid search |
| `os.makedirs('results', exist_ok=True)` | overwrites `experiments.pkl` |
| `REPORT_DIR = Path('results')` followed by `REPORT_BUDGET = 5000` | tunes the hybrids and runs the test |
| `with (REPORT_DIR / 'report.pkl')`, which registers the hybrids and calls `run_grid` | larger budget (about 7 min) |

The other cells load `experiments.pkl`, `report.pkl` and `long_budget.pkl`, redraw the figures
and rewrite the submission files.

## Seeds

Every run uses its own `numpy.random.default_rng(seed)`.
Tuning: 0-2, test: 100-109, larger budget: 200-229.

## Checking a solution

```python
validate_solution('data/large_instance.data', 'results/submission/large_instance.txt')
```

This checks the number of points, the dimension, that every point is from the input and none is
repeated, and recomputes `Q` from the coordinates. The submission cell runs it for every instance.
