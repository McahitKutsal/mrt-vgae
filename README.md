# MRT-VGAE

Multi-Relational Temporal Variational Graph Autoencoder for geopolitical link prediction.

## Overview

This repository contains an academic implementation of an MRT-VGAE model for international relations prediction. The project combines:

- a real-world, multi-source graph data pipeline
- a temporal variational graph autoencoder model
- a multi-relation decoder for type-specific edge prediction
- training strategies such as focal loss, semi-hard negative sampling, and cyclical KL annealing

The academic paper supporting this work is available as `MRT_VGAE paper.docx`.

## Files

- `real_data_pipeline (5).ipynb` — data ingestion and preprocessing pipeline
- `high_accuracy_diplomatic_vgae_with_split__2_ (6).ipynb` — model architecture, training, evaluation, and prediction visualization
- `MRT_VGAE paper.docx` — academic paper describing the model, dataset, and experiments
- `processed_graph_sequence.pt` — serialized PyTorch graph sequence dataset produced by the pipeline
- `README.md` — this project overview
- `.gitignore` — repo ignore rules
- `requirements.txt` — Python package requirements

## Data Sources

The dataset is assembled from multiple international relations and development sources for years 2000–2014:

- Correlates of War (trade, alliances)
- Uppsala Conflict Data Program (conflict events)
- World Bank development indicators
- Varieties of Democracy (V-Dem) indicators

## Relation Types

The current pipeline and model are configured for three edge relation types:

1. Trade
2. Military/Security
3. Conflict

## Setup

1. Create a Python environment.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. If necessary, install `torch-geometric` using the appropriate command for your platform and PyTorch version. Example:

```bash
python -m pip install torch-geometric
```

## Usage

1. Run `real_data_pipeline (5).ipynb` to build the processed graph dataset and save `processed_graph_sequence.pt`.
2. Run `high_accuracy_diplomatic_vgae_with_split__2_ (6).ipynb` to load the dataset, train the MRT-VGAE, and evaluate predictions.

## Notes

- The repository includes the serialized graph dataset file `processed_graph_sequence.pt` so the model notebook can run without re-building the entire dataset from scratch.
- This is an academic research project and is intended to support reproducibility and further exploration in multi-relational temporal graph prediction.

## GitHub Push Ready

Initialize the repository and commit the files with:

```bash
git init
git add .
git commit -m "Initial academic MRT-VGAE project commit"
```

Then add your remote and push.
