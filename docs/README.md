# Research Documentation

## Negative Transfer Prevention in Vision-Language Models

This directory contains the research documentation for our
negative transfer prevention experiments using Qwen2.5-VL,
LoRA, sparse expert selection and Activation-Guided
Orthogonal (AGO) loss.

## Recommended Reading Order

### 1. Beginner-Friendly Workflow Guide

[Read the Workflow Guide](./Negative_Transfer_Prevention_Workflow.pdf)

Recommended for first-time readers.

- Research motivation and fundamental concepts
- Visual examples
- Complete experimental workflow
- Explanation of technical terminology

### 2. Overall Research Documentation

[Read Overall Documentation](./Prevention_Overall_Documentation.pdf)

- Research objectives and background
- Reference papers and datasets
- Model and adapter architecture
- Prevention methodology
- Prediction and prevention integration plans
- Research limitations and future directions

### 3. Experiment Steps

[Read Experiment Steps](./Prevention_Experiment_Steps.pdf)

- Experimental preparation
- Baseline evaluation
- Reference adapter construction
- Independent fine-tuning conditions
- AGO influence diagnostics
- Experimental execution sequence

### 4. Methodology and Results

[Read Methodology and Results](./Prevention_Methodology_and_Results.pdf)

- Mathematical formulations
- Model configuration and hyperparameters
- Sparse LoRA implementation
- AGO loss calculation
- Gradient and optimizer analysis
- Experimental results and interpretation
- Validation and reproducibility

## Research Status

The current work includes a completed pilot and AGO
influence diagnostic experiment.

The diagnostic confirms that AGO influences model
parameter updates after training begins.

Final prevention effectiveness, IIMM-based identification
and selective pairwise AGO protection remain under
investigation.

## Repository Navigation

- [Main Repository](../README.md)
- [Experimental Notebooks](../notebooks/)
- [Experimental Reports](../reports/)
