# De Novo Drug Design Using GraphINVENT (Graph Neural Networks)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jianurr/graphinvent-de-novo-molecular-design/blob/main/notebooks/GraphINVENT_De_Novo_Design_Tutorial.ipynb)

A complete, reproducible Google Colab tutorial for **graph-based de novo molecular generation** using **GraphINVENT** (PyTorch + RDKit). This workflow walks through environment setup, Gated Graph Neural Network (`GGNN`) training, de novo molecule generation, post-processing, and RDKit physicochemical/2D visualization—and can be adapted to any custom SMILES dataset.

---

## Overview

**GraphINVENT** is a modular deep learning platform that generates novel molecules **one atom and bond at a time** using Graph Neural Networks (GNNs), without hardcoding explicit chemical rules.

1. **Graph Deconstruction (Preprocessing):** Training molecules are deconstructed via modified breadth-first search (BFS) into subgraph sequences paired with Action Probability Distributions (APDs).
2. **GNN + Global Readout:** Supports 6 GNN architectures (`MNN`, `GGNN`, `S2V`, `AttGGNN`, `AttS2V`, `EMN`) that output probabilities over three construction actions: `fadd` (add atom + bond), `fconn` (connect/ring closure), and `fterm` (terminate).
3. **Training Objective:** Minimizes **KL-Divergence** between target APDs and predicted APDs using mini-batches and Adam.
4. **Generation & Evaluation:** Samples novel molecular graphs from an empty graph, filters invalid placeholders (`Xe`), and evaluates **Validity**, **Uniqueness**, **Novelty**, and drug-likeness (**MW**, **LogP**, **QED**, **TPSA**).

---

## Repository Structure

```text
graphinvent-de-novo-molecular-design/
├── README.md                                        # Architecture overview, custom dataset guide & results
├── .gitignore                                       # Ignores Miniconda installers, checkpoints & zips
├── notebooks/
│   └── GraphINVENT_De_Novo_Design_Tutorial.ipynb    # End-to-end Google Colab tutorial
└── results/
    ├── valid_generated_molecules.smi                # Cleaned unique valid generated SMILES
    ├── generated_molecules_properties.csv           # MW, LogP, QED, HBD, HBA, TPSA & novelty table
    ├── generated_molecules_grid.png                 # RDKit 2D grid of top generated molecules
    └── property_distributions.png                   # Physicochemical distribution histograms
```

---

## Adapting This Workflow for Any Custom Dataset

This pipeline is reproducible for **any target-focused or general chemical dataset** (e.g., ChEMBL actives, kinase inhibitors, or ZINC subsets):

1. Prepare three SMILES files (`train.smi`, `valid.smi`, `test.smi`) with one SMILES per line inside `/content/GraphINVENT/data/pre-training/<your_dataset>/`.
2. In **Step 3** of the notebook, update `DATASET`, `atom_types`, `formal_charge`, and `max_n_nodes` to cover all elements, charges, and maximum heavy-atom count in your dataset.
3. Run **Step 3** once with `JOB_TYPE = "preprocess"` to build the HDF5 graph datasets.
4. Switch `JOB_TYPE = "train"` to train the model, then run **Step 4** (`JOB_TYPE = "generate"`) and **Step 5** (RDKit analysis & visualization).

---

## Key Improvements Over the Original Demo Notebook

* Uses clean Python script runners (`run_train.py`, `run_generate.py`) inside the `graphinvent` Conda environment.
* Explicitly sets `generation_epoch = 100` so generation samples from the fully trained checkpoint rather than defaulting to Epoch 30.
* Automates Epoch 100 `.smi` collection and invalid-graph (`Xe` / empty line) filtering.
* Adds automated **Validity / Uniqueness / Novelty** scoring, RDKit drug-likeness profiling (`QED`, `MW`, `LogP`, `TPSA`), and **2D molecular grid visualization**.

---

## Results Preview

Once you run the notebook and add your `results/` images, they will render directly below:

### Top 12 Generated Molecules (Ranked by QED)
![Generated Molecules Grid](results/generated_molecules_grid.png)

### Physicochemical Property Distributions
![Property Distributions](results/property_distributions.png)

---

## References

1. Mercado, R., Rastemo, T., Lindelöf, E., Klambauer, G., Engkvist, O., Chen, H., & Bjerrum, E.J. **Graph networks for molecular design.** *Machine Learning: Science and Technology* 2, 025023 (2021). https://doi.org/10.1088/2632-2153/abcf91
2. GraphINVENT Official Repository: https://github.com/MolecularAI/GraphINVENT
