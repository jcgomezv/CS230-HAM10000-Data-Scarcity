# cs230 Deep Neural Netorks TermProject


Abstract

We investigate how transfer learning and model architecture affect seven-class dermoscopic skin-lesion classification when labeled training data are limited. Using HAM10000, we compare EfficientNetB0, ResNet50, and a small Vision Transformer (ViT-Small/16), with lesion-level train/validation/test partitioning to reduce image-level leakage. We evaluate frozen feature extractors and partial fine-tuning across 100%, 75%, 50%, 25%, and 10% of the training data, emphasizing macro F1 and balanced accuracy alongside melanoma recall. In the notebook’s baseline scarcity comparison, the fine-tuned ViT achieves the highest macro F1 at every data fraction. In separate hyperparameter tuning experiments, ViT continues to outperform macro F1 of other architectures at full data. We additionally study temperature scaling and confidence-based selective prediction to examine reliability beyond accuracy. These findings suggest that pretrained transformers can be competitive in label-constrained dermatology classification, although calibration, clinical relevance, and independent test-set generalization require careful assessment. We also find that ViT Risk-Coverage out-performs other architectures at low data (i.e. 10% of training set), while ResNet50 becomes very competitive at about 50% coverage.

