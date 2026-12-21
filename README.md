# ABMBoneMarrow

An agent-based model of **multiple myeloma in the bone marrow** under **T-cell engager (TCE) therapy**, written in Java on top of the [HAL](http://halloworld.org/) hybrid modeling library, with a Python script that analyzes the output (and begins to fit a compact ODE model to it).

The question behind it: when T cells are redirected to myeloma cells, which T cells do the work (active, inactive, exhausted), and how does the tumor escape (myeloma cells that lose the BCMA target)? A spatial model lets cell contact, crowding and chemokine gradients matter in a way a well-mixed ODE cannot. The plan was to summarize it with a compact ODE fit, which is started but not finished.

<p align="center">
  <img src="docs/images/simulation.gif" width="460" alt="Animation of one simulated run: myeloma cells fill the marrow around a bone block while T cells move through the tissue">
</p>

*One replicate, 200 simulated days (one frame per 2 days). Myeloma cells (dark) spread from around the bone block (white square), T cells enter, and resistant clones (red) emerge.*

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

### Reading the pictures

| Color | Cell |
|---|---|
| dark purple | myeloma (BCMA+) |
| red | resistant myeloma (BCMA-) |
| teal | active T cell |
| orange | inactive T cell |
| magenta | exhausted T cell |
| white block with a blue edge | bone (lining on the edge) |
| light pink / white dots | empty marrow space |

![Snapshots of one run at day 6, 100 and 200](docs/images/snapshots.png)

The cell counts for the same setup (mean of 4 replicates, log scale), as plotted by `data_analysis.py`:

![Mean cell counts over 200 days](docs/images/population-dynamics.png)

Reading it: active T cells (green) peak within the first days and then decline, exhausted T cells (red) rise and then taper off, myeloma (blue) keeps growing, and the resistant population (red dashed) rises and plateaus. Under these default parameters the therapy does not control the tumor, which is one reason the parameters are marked as unverified. These images come from the default scenario, with 4 replicates instead of the default 12 for speed. Your runs will differ because the model is stochastic.

## Outputs

For each replicate the model writes, to `ABMBoneMarrow/output/act:<n>_in:<n>_ex:<n>_start:<d>_duration:<d>/`:

- `CellCounts_<i>.csv`, the population of every cell type over time
- `CellVid_<i>.gif` and `CXCL9Vid_<i>.gif`, the lattice and the chemokine field

## Running it

**Simulation** (Java 17+ and [Maven](https://maven.apache.org/)). HAL's source is in this repo, and Maven downloads the graphics libraries (LWJGL, with the right natives for your OS) on the first build. No jar files are stored in the repo.

```bash
mvn compile exec:java        # builds HAL and the model, then runs ABMBoneMarrow.GridLattice
```

A window shows the cells and CXCL9 as the run goes. Set `VISUALS = false` to turn the display off, and change the scenario in the `experimentsList` block at the top of `GridLattice.java`. Output is written under `ABMBoneMarrow/output/`, relative to the repo root. In IntelliJ IDEA, open the folder and import it as a Maven project, then run `ABMBoneMarrow.GridLattice`. For other ways to set up HAL, see the [HAL setup guide](https://halloworld.org/setup.html).

**Analysis and plots** (Python):

```bash
cd ABMBoneMarrow/src
pip install -r requirements.txt     # matplotlib, scipy, numpy, lmfit
python data_analysis.py
```

`data_analysis.py` reads the `CellCounts_*.csv` files, averages the replicates, and plots the mean cell counts (saved as a PNG in `ABMBoneMarrow/output/figures/`). Set `iterations` at the top of the script to the number of replicates you ran. The same file also holds a five-compartment ODE (inactive, exhausted and active T cells, sensitive and resistant myeloma) with an `lmfit` least-squares fit to the ABM averages. That fitting block is currently commented out in `main()`, so it's work in progress.

## Repository layout

```
ABMBoneMarrow/GridLattice.java     the model: cell types, CXCL9 field, therapy, main loop
ABMBoneMarrow/src/                 plotting, plus an ODE fit that is still commented out (Python)
docs/images/                       images used in this README
pom.xml                            Maven build (HAL and the model, LWJGL dependencies)
HAL/                               Hybrid Agent Library, used as is
Examples/, Testing/                HAL's own examples and tests
HAL_README.md                      the original HAL README
```

## Credits and license

The model and analysis in `ABMBoneMarrow/` are my work. They run on **HAL**, created by Rafael Bravo and Jeffrey West and others, and developed at the H. Lee Moffitt Cancer Center. If you use HAL, please cite [Bravo et al., PLOS Computational Biology 2020](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1007635). Both the library and this project are under the MIT License (see `LICENSE`).
