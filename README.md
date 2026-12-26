# Quaternion Fourier–HOG Feature Fusion for Deepfake Detection

## Overview

This repository provides the implementation and experimental resources for the proposed HOG–QFT–EFFS deepfake detection framework.

The framework integrates spatial-gradient information extracted using Histogram of Oriented Gradients (HOG) with magnitude and phase-derived frequency features obtained through a fixed-axis Quaternion Fourier Transform (QFT). These heterogeneous feature representations are refined through an Enhanced Feature Fusion Stage (EFFS) before classification using a multilayer perceptron (MLP) head.

## Datasets

The framework is evaluated on three benchmark datasets:

- The Face Deepfake Detection Challenge (FDDC)
- Celeb-DF(V2)
- FaceForensics++ (FF++)

The experimental protocol preserves the official development and test separation for FDDC, adopts the official Celeb-DF(V2) test list, and maintains the official FaceForensics++ partition assignments for the selected video subset.

## Experimental Evaluation

The experimental evaluation includes:

- Intra-dataset evaluation
- Five-seed statistical analysis
- Comparative baseline evaluation
- Component-level ablation
- Matched per-channel FFT comparison
- Exploratory quaternion-axis sensitivity analysis
- Manipulation-specific evaluation
- Cross-domain generalization
- Cross-compression evaluation
- Stage-wise computational latency analysis

Repeated evaluations use random seeds 42, 123, 2026, 7, and 99.

The findings characterize the contribution of spatial–frequency feature fusion while identifying limitations associated with class imbalance, dataset shift, manipulation characteristics, and training variability. Detailed quantitative results and methodological descriptions are reported in the associated manuscript.
