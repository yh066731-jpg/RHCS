# RHCS: paper experiment artifact

Role-Aware Hierarchical Collaborative Scheduling (RHCS) combines Role-Aware
BIRCH (RA-BIRCH) with Resource-Implicit LazyK (RI-LazyK). 




## Layout

```text
configs/                    Paper settings and selected experiment plan
code/CpOL-AsHs/              Unchanged formal algorithm/adapter modules
code/BGUP-LazyK/             Supplied reference backend (see license notice)
data/Mat/                   The twelve processed inputs
data/dataset_manifest.csv   Shapes, counts, and original input hashes
reference/main/             Archived formal results, filtered to paper methods
reference/supplementary/    Separate JS/KL and process-count observations
reference/clustering_process/  Archived per-round and per-setting source data
reference/visualization/    Leaf memberships, task outcomes, fixed urban window
plotting/                   Python figure generators
provenance/                 Recorded environment and source-file hashes
tests/                      Artifact scope and implementation-equivalence tests
docs/                       Experimental semantics and release checklist
```

## Environment



```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install -r requirements-test.txt
python run_experiments.py check
```



## Quick validation: no formal rerun

```bash
python run_experiments.py plan
PYTHONHASHSEED=0 python -m pytest -q tests code/CpOL-AsHs/test_js_cached_split.py
python run_experiments.py smoke
```



## Reproduce the recorded summaries and figures


```bash
python summarize_results.py
python plotting/plot_main_results.py --out-root outputs/figures --dpi 800
python analyze_clustering_process.py
python plotting/plot_clustering_complementarity.py --out-dir outputs/complementarity --dpi 800
python plotting/plot_visualization.py --out-dir outputs/visualization
```



## Run new formal experiments



| Group | Comparison | Settings | Display rows |
|---|---|---|---:|
| 1 | No decomposition; RI-LazyK vs five scheduling baselines | Four basic datasets × 5/10/15 min | 72 |
| 2 | RI-LazyK fixed; RA-BIRCH vs nine decompositions | Same twelve settings | 120 |
| 3 | RHCS vs five overall baselines | Same twelve settings | 72 |
| 4 | Same six frameworks; entity count / map size varied | Gaussian and Uniform, interval 10 min | 72 |



Start with one **complete** representative case:

```bash
python run_experiments.py run --groups group2 --datasets Gaussian-1 --methods RA-BIRCH --intervals 10 --out-root outputs/one_formal_case
```

Run each group in its own result root, or the entire deduplicated plan:

```bash
python run_experiments.py run --groups group2 --out-root outputs/group2
python run_experiments.py run --groups group3 --out-root outputs/group3
python run_experiments.py run --groups group4 --out-root outputs/group4
python run_experiments.py run --out-root outputs/all --allow-expensive-global-graphs
python run_experiments.py run --out-root outputs/all --allow-expensive-global-graphs --resume
```


## Independent supplementary controls

```bash
python run_supplementary.py --plan-only
python run_supplementary.py --part divergence --out-root outputs/divergence
python run_supplementary.py --part parallel --out-root outputs/parallel
```



