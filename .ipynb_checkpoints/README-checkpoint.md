# Side‑Channel Analysis of AES Power Traces (CPA / DPA)

Recover AES key bytes from power traces using classical side‑channel techniques (trace exploration → leakage modeling → CPA).

## What this repo demonstrates
- Practical SCA workflow on real traces (`.ets`)
- Use of `estraces` + `scared` containers/attacks
- Clean, reproducible Python analysis (configurable paths, deterministic runs where relevant)
- Clear write‑up: assumptions, results, limitations, and next steps

Place trace files under:

```
SideSCA-Traces-Public/
  traces_part_1.ets
  traces_part_2.ets
  traces_part_3.ets
```

Then open: `notebooks/sca_project.ipynb`
