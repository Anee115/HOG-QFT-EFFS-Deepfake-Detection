# HOG-QFT-EFFS-Deepfake-Detection
# Quaternion Fourier–HOG Feature Fusion for Deepfake Detection

This repository contains the implementation and experimental resources for the
proposed HOG–QFT–EFFS deepfake detection framework.

The framework combines spatial information extracted using Histogram of Oriented
Gradients (HOG) with frequency-domain descriptors derived from a fixed-axis
Quaternion Fourier Transform (QFT). The heterogeneous feature streams are refined
through an Enhanced Feature Fusion Stage (EFFS) and subsequently classified using
a multilayer perceptron classification head (MLP-Head).

The framework is evaluated on three benchmark datasets: The Face Deepfake
Detection Challenge (FDDC), Celeb-DF(V2), and FaceForensics++ (FF++). Across five
independent random seeds, the proposed method achieves accuracies of
97.60 ± 1.19%, 98.26 ± 0.26%, and 81.03 ± 6.68% on FDDC, Celeb-DF(V2), and
FF++, respectively, with corresponding ROC-AUC values of 99.74 ± 0.18%,
98.86 ± 1.01%, and 91.65 ± 1.88%.

A matched channel-wise FFT control is evaluated under the same five-seed protocol,
achieving mean accuracies of 94.46 ± 1.69%, 83.97 ± 11.42%, and 71.27 ± 6.01%
on FDDC, Celeb-DF(V2), and FF++, respectively. Additional manipulation-specific,
ablation, and cross-domain experiments are included to examine feature
contributions, run-to-run stability, and source–target generalization.

The results indicate that the proposed spatial–frequency fusion strategy provides
complementary information for deepfake detection, while performance remains
sensitive to dataset characteristics, manipulation type, initialization, and
cross-domain distribution shift.
