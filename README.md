# Negative Transfer Prevention in Vision-Language Models
## 📚 Research Documentation

For a complete understanding of this research, follow
the recommended reading order below.

| No. | Document | Description |
|---|---|---|
| 01 | [Beginner-Friendly Workflow](./docs/Negative_Transfer_Prevention_Workflow.pdf) | Fundamental concepts and complete workflow |
| 02 | [Overall Documentation](./docs/Prevention_Overall_Documentation.pdf) | Research background, datasets, references and future plans |
| 03 | [Experiment Steps](./docs/Prevention_Experiment_Steps.pdf) | Step-by-step experimental execution |
| 04 | [Methodology and Results](./docs/Prevention_Methodology_and_Results.pdf) | Mathematical formulations, implementation and results |

## 📂 Repository Resources

| Resource | Description |
|---|---|
| [Documentation](./docs/) | Complete research documentation |
| [Notebooks](./notebooks/) | Google Colab experiment notebooks |
| [Reports](./reports/) | Experimental outputs and diagnostic results |

---
**Project:** CSE499A Research Project  
**Research Area:** Vision-Language Models, Transfer Learning, and Parameter-Efficient Fine-Tuning  
**Base Model:** Qwen2.5-VL-3B-Instruct

## 1. Research Overview

This project investigates methods for mitigating negative transfer during task-specific fine-tuning of Vision-Language Models (VLMs).

The main objective is to reduce performance degradation on target tasks when a model is fine-tuned on a different source task.

Our prevention approach investigates Rank-1 LoRA Expert Pool decomposition and Activation-Guided Orthogonal (AGO) regularization, inspired by the third reference paper.

## 2. Research Foundation

Our research is based on three complementary research directions:

- **Paper 1 — Prediction:** Predicting potential negative transfer between vision-language tasks.
- **Paper 2 — Experimental Framework:** Independent task-wise LoRA fine-tuning and cross-task transfer evaluation.
- **Paper 3 — Prevention:** Rank-1 LoRA Expert Pool and Activation-Guided Orthogonal regularization.

The prevention implementation adapts the continual-learning-inspired AGO mechanism to an independent task-wise fine-tuning setting.

## 3. Proposed Prevention Method

Our proposed research investigates a reference-adapter-guided, pairwise AGO framework.

The main components are:

1. Rank-1 LoRA Expert Pool decomposition.
2. Sparse expert selection.
3. Frozen reference adapters.
4. Activation-frequency-based expert identification.
5. Pairwise orthogonality regularization.
6. Cross-task evaluation to measure prevention effectiveness.

The goal is to protect important parameter directions associated with predicted negative-transfer target tasks while learning a source task.

**Note:** This is an experimental research adaptation. Its effectiveness and final formulation remain subject to validation.

## 4. Experimental Environment

| Component | Configuration |
|---|---|
| Base model | Qwen2.5-VL-3B-Instruct |
| Fine-tuning | LoRA |
| Initial LoRA rank | 8 |
| Initial LoRA alpha | 16 |
| Expert pool | 8 Rank-1 experts |
| Sparse selection | Top 4 experts |
| Dataset | BLINK / prepared BLINK subset |
| Evaluation | Cross-task evaluation |
| Main evaluation metric | Performance Gain Factor (PGF) |

These are initial experimental settings and may be revised following protocol alignment and validation.

## 5. Repository Structure

```text
CSE499A_Negative_Transfer_Prevention/
│
├── README.md
│
├── notebooks/
│   ├── Paper3_Qwen_AGO_References_Colab.ipynb
│   └── Paper3_AGO_Influence_Diagnostic_Colab.ipynb
│
├── src/
│   ├── rank1_expert_pool.py
│   ├── pairwise_ago.py
│   ├── adapter_loader.py
│   ├── train_prevention.py
│   └── evaluate_transfer.py
│
├── configs/
│   ├── experiment_config.yaml
│   └── prevention_config.yaml
│
├── reports/
│   ├── summary.json
│   ├── influence_summary.csv
│   └── layer_gradients.csv
│
└── docs/
    ├── research_methodology.md
    ├── paper3_adaptation.md
    └── experimental_plan.md
```

The structure represents the intended organization. Components will be added as they are prepared and validated.

## 6. Prediction and Prevention Integration

The prevention framework is designed to receive directed source-target negative-transfer predictions from the prediction component.

The proposed workflow is:

1. Receive predicted negative-transfer relationships.
2. Identify the corresponding frozen reference adapters.
3. Select important Rank-1 experts.
4. Apply pairwise AGO regularization during source-task fine-tuning.
5. Evaluate all relevant target tasks.
6. Compare prevention performance against baseline methods.

The prediction interface and final prediction methodology will be aligned with the validated outputs of the prediction research component.

## 7. Experimental Comparisons

The planned experimental comparisons include:

- Standard LoRA.
- Sparse Rank-1 LoRA Expert Pool.
- Sparse Rank-1 LoRA with pairwise AGO.
- Ablation experiments with alternative reference-selection strategies.

## 8. Current Research Status

- [x] Initial Rank-1 Expert Pool implementation prepared.
- [x] Reference-adapter experiment notebook prepared.
- [x] AGO influence diagnostic notebook prepared.
- [x] Preliminary diagnostic experiment conducted.
- [ ] Verify existing reference adapter checkpoints.
- [ ] Finalize prediction-prevention integration.
- [ ] Validate pairwise AGO implementation.
- [ ] Conduct complete multi-seed experiments.
- [ ] Complete cross-task PGF evaluation.
- [ ] Perform statistical analysis and ablation studies.

## 9. Dataset

Dataset source: [BLINK Smoke Dataset](https://huggingface.co/datasets/Bilash911/blinksmoke)

The dataset is maintained separately from this GitHub repository.

## 10. Reproducibility

All experiments should document:

- Base-model checkpoint and revision.
- Dataset versions and splits.
- Adapter configurations.
- Random seeds.
- Optimizer and training parameters.
- Prediction outputs.
- Training logs.
- Evaluation results.

Only verified experimental results should be reported as final findings.

## 11. Research Collaboration

This repository contains the prevention component of our collaborative CSE499A research project.

It is intended to support methodology review, code inspection, experimental reproducibility, and integration with the negative-transfer prediction component.

**Research status:** Work in progress.
