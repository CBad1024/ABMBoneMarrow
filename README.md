# ABMBoneMarrow

An agent-based model of **multiple myeloma in the bone marrow** under **T-cell engager (TCE) therapy**, written in Java on top of the [HAL](http://halloworld.org/) hybrid modeling library, with a Python script that fits a compact ODE model to the simulation output.

The question behind it: when T cells are redirected to myeloma cells, which T cells do the work (active, inactive, exhausted), and how does the tumor escape (myeloma cells that lose the BCMA target)? A spatial model lets cell contact, crowding and chemokine gradients matter in a way a well-mixed ODE cannot, and the ODE fit gives a way to summarize it.

> **Status: research code.** It was written as part of a research project in summer 2024 and is shared as it was left. Some parameters are placeholders and some rules are unfinished, and the code marks them (`NOT CLINICALLY VERIFIED`, `FIXME`). For example, the rule for TCE-bound T cells meeting BCMA-negative cells is still a stub. Treat the output as a modeling exercise, not a prediction.

## What the model contains

A 160 x 150 lattice with one agent per site, stepped hourly for 200 days.

| Agent | Role in the model |
|---|---|
| **Myeloma (BCMA+)** | Divides and dies; produces CXCL9; can mutate into a resistant cell by losing BCMA |
| **Resistant myeloma (BCMA-)** | Divides at 90% of the myeloma rate; is meant to escape TCE-directed killing |
| **Active T cells** | Move up the CXCL9 gradient, kill adjacent myeloma cells, divide, and die of age after 30 days |
| **Inactive T cells** | While therapy is on, can bind a TCE and become active |
| **Exhausted T cells** | Active T cells that become exhausted when PD-L1 exposure exceeds their PD-1 threshold; they stop killing |
| **Bone and lining** | A square block (about 13% of the grid) that myeloma cells are seeded around |

- **CXCL9** is a diffusing field (a PDE grid solved with HAL's ADI scheme). Myeloma cells secrete it, it decays, and T cells climb it.
- **TCE therapy** is a switch with a start day and a duration. While it is on, inactive T cells have a per-step chance of picking up a TCE.
- Each run is one stochastic replicate. The experiment list sets initial counts of active, inactive and exhausted T cells and of myeloma cells, TCE start and duration, and the number of replicates (12 by default, run in parallel with Java streams).

## Outputs

For each replicate the model writes, to `ABMBoneMarrow/output/act:<n>_in:<n>_ex:<n>_start:<d>_duration:<d>/`:

- `CellCounts_<i>.csv`, the population of every cell type over time
- `CellVid_<i>.gif` and `CXCL9Vid_<i>.gif`, the lattice and the chemokine field

## Running it

**Simulation** (Java 17+ and [Maven](https://maven.apache.org/)). HAL's source is in this repo, and Maven downloads the graphics libraries (LWJGL, with the right natives for your OS) on the first build. No jar files are stored in the repo.

```bash
mvn compile                                   # builds HAL and the model
mvn exec:java                                 # runs ABMBoneMarrow.GridLattice
```

A window shows the cells and CXCL9 as the run goes. Set `VISUALS = false` to turn the display off, and change the scenario in the `experimentsList` block at the top of `GridLattice.java`. Output is written under `ABMBoneMarrow/output/`, relative to the repo root. In IntelliJ IDEA, open the folder and import it as a Maven project, then run `ABMBoneMarrow.GridLattice`. For other ways to set up HAL, see the [HAL setup guide](https://halloworld.org/setup.html).

**ODE fit and plots** (Python):

```bash
cd ABMBoneMarrow/src
pip install -r requirements.txt     # matplotlib, scipy, numpy, lmfit
python data_analysis.py
```

`data_analysis.py` reads the `CellCounts_*.csv` files, averages the replicates and integrates a five-compartment ODE (inactive, exhausted and active T cells, sensitive and resistant myeloma), fitting its parameters to the ABM with `lmfit`. Figures go to `ABMBoneMarrow/output/figures/`.

## Repository layout

```
ABMBoneMarrow/GridLattice.java     the model: cell types, CXCL9 field, therapy, main loop
ABMBoneMarrow/src/                 ODE fitting and plotting (Python)
pom.xml                            Maven build (HAL and the model, LWJGL dependencies)
HAL/                               Hybrid Agent Library, used as is
Examples/, Testing/                HAL's own examples and tests
HAL_README.md                      the original HAL README
```

## Credits and license

The model and analysis in `ABMBoneMarrow/` are my work. They run on **HAL**, created by Rafael Bravo and Jeffrey West and others, and developed at the H. Lee Moffitt Cancer Center. If you use HAL, please cite [Bravo et al., PLOS Computational Biology 2020](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1007635). Both the library and this project are under the MIT License (see `LICENSE`).
