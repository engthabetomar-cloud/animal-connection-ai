# Project plan — Audio Intelligence v0.1

## Objective

Build a reproducible cloud-based research prototype that classifies selected dog and cat vocalization audio. The initial objective is sound recognition/classification, not animal-language translation.

## Scope

- Species: dogs and cats.
- Input: audio recordings.
- Output: predicted sound class(es), confidence scores, and an uncertainty-aware explanation of the model output.
- Excluded claims: exact translation, definitive emotion detection, or claims about an animal's thoughts and intentions.

## Work packages

### 1. Dataset discovery
- Find openly accessible dog/cat audio datasets.
- Check license, permitted use, provenance, recording conditions, and label quality.
- Create a dataset register before downloading or using data.
- Do not upload dataset archives or private recordings to Git.

### 2. Label design
- Start with labels actually supported by the selected datasets.
- Document ambiguous, overlapping, and unknown sounds.
- Avoid inventing semantic labels that the data cannot support.

### 3. Audio pipeline
- Validate file format, sample rate, duration, clipping, and corrupted files.
- Standardize preprocessing in versioned scripts/notebooks.
- Keep splits separated by source/recording where possible to reduce leakage.

### 4. Baseline model
- Establish a simple baseline before trying larger pretrained audio models.
- Track experiments, parameters, dataset versions, and random seeds.
- Compare models using macro-F1, per-class precision/recall, confusion matrix, and calibration where practical.

### 5. Evaluation
- Keep a held-out test set untouched during model selection.
- Document class imbalance and dataset limitations.
- Test robustness across different recording environments when the data permits.

### 6. Demo and release
- Publish a demo only after a reproducible evaluation.
- Include model card, intended use, limitations, and dataset attribution.
- Display uncertainty; do not present model output as a definitive interpretation of animal intent.

## Cloud workflow

1. Use GitHub as the source of truth for code and documentation.
2. Run experiments in cloud notebooks (initially Kaggle, subject to available resources).
3. Store large datasets and checkpoints in appropriate dataset/model storage, not Git history.
4. Version code, configs, and experiment metadata in this repository.
5. Publish validated model artifacts and a demo through Hugging Face when ready.

## Immediate next decision

Before implementing the pipeline, select the initial dataset and confirm its license, labels, and suitability. The repository should not assume a particular dataset or label taxonomy until this review is complete.
