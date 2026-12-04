# Online Bipolar Self-Narrative

A computational study of self-narration in bipolar disorder communities on Reddit, combining NLP-based classification and clustering with qualitative discourse analysis.

Master's thesis, MSc Social Data Science, University of Copenhagen (2026).

## Repository Structure

├── datasets/ 

├── notebooks/       # Analysis notebooks (embedding, clustering, evaluation)

├── src/             # Pipeline scripts

├── results/         # Cluster outputs, figures, evaluation metrics

├── thesis/          # Full thesis PDF (English)

└── README.md

## Overview

This project investigates how individuals with bipolar disorder narrate their lived experiences in online communities. Using a corpus of Reddit posts from r/bipolar, r/BipolarReddit, and r/bipolar2, the project:

1. Classifies posts as self-narration vs. other content
2. Clusters self-narration posts to identify recurring narrative patterns
3. Applies close qualitative reading to characterize a two-axis typology of narratives

## Data

- Source: r/bipolar, r/BipolarReddit, r/bipolar2 (via Pushshift/ConvoKit)
- Corpus size: ~1.27M raw utterances → ~933K after preprocessing → ~639K classified as self-narration
- **Note**: Raw Reddit data is not included in this repository for privacy reasons. 
  See `Ethics & Privacy` below.
- Download path: see dataset_from_convokit.ipynb in file notebooks.

## Methods

- **Classification**: SetFit fine-tuned on intfloat/e5-base-v2, based on four criteria 
  (agentive self-reference, experiential content, temporal grounding, agentive primacy)
- **Clustering**: E5 embeddings → UMAP (n_neighbors=30, n_components=5) → HDBSCAN 
  (min_cluster_size=100), yielding 34 clusters
- **Qualitative analysis**: Close reading informed by narrative frameworks 
  (Frank, Bamberg, Labov) and positioning theory



## Ethics & Privacy Statement

This project uses publicly available Reddit posts from mental-health-related communities. 
tba.

## Setup

```bash
pip install -r requirements.txt

# to be added
```

## Thesis

Full thesis PDF in the file
