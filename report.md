# 📄 Self-Pruning Neural Network — Case Study Report

## 🧠 Overview

In this project, we implemented a self-pruning neural network that learns to remove unnecessary weights during training. Instead of performing pruning as a post-processing step, the network incorporates learnable gate parameters that dynamically control whether each weight is active or pruned.

Each weight is associated with a gate value:
- Gate ≈ 1 → weight is active  
- Gate ≈ 0 → weight is pruned  

This enables the model to learn a **sparse representation** while maintaining predictive performance.

---

## 🔧 Methodology

### 1. Prunable Linear Layer

We designed a custom `PrunableLinear` layer that includes:
- Standard weight and bias parameters  
- Additional learnable `gate_scores`  

During the forward pass:
- Gate values are computed using a sigmoid function  
- Final weights are obtained as:  
  **pruned_weight = weight × gate**

This allows the model to suppress less important connections during training.

---

### 2. Sparsity Regularization

We introduce a sparsity loss term based on the L1 norm of gate values:

**Total Loss = Classification Loss + λ × Sparsity Loss**

Since gate values lie between 0 and 1, minimizing their L1 norm encourages many gates to approach zero, effectively pruning the corresponding weights.

To ensure numerical stability, we use the mean of gate values instead of the sum.

---

## 📊 Results

| Lambda | Test Accuracy (%) | Sparsity (%) |
|--------|------------------|--------------|
| 1e-4   | 54.29            | 28.89        |
| 1e-3   | 54.19            | 29.07        |
| 1e-2   | 53.93            | 29.65        |

---

## 🔍 Observations

Despite increasing λ, sparsity remained relatively stable (~29%). This suggests that within the tested range, the model converged to a balance between accuracy and pruning. The regularization strength was sufficient to induce sparsity but not strong enough to significantly alter the sparsity pattern.

This behavior indicates that L1 regularization encourages sparsity, but stronger regularization or alternative formulations may be required to observe a more pronounced sparsity–accuracy trade-off.

---

## 📉 Gate Value Distribution

The histogram of gate values shows a **bimodal distribution**, with a large concentration near 0 and another near 1.

- Values near **0** → pruned weights  
- Values near **1** → important weights retained  
- Few values in the intermediate range → decisive pruning behavior  

This confirms that the model successfully learns to distinguish between useful and non-useful connections.

---

## 🎯 Conclusion

The self-pruning neural network successfully learns a sparse representation by dynamically disabling less important weights during training.

Key takeaways:
- L1-based sparsity regularization is effective in inducing pruning  
- The model achieves a good balance between accuracy and sparsity  
- Gate values exhibit near-binary behavior, indicating clear pruning decisions  

Overall, this approach demonstrates how neural networks can be made more efficient without significantly compromising performance.

---

## 🚀 Future Improvements

- Explore stronger or adaptive regularization strategies  
- Apply the approach to convolutional neural networks  
- Implement hard thresholding for explicit pruning  
- Optimize hyperparameters for better sparsity–accuracy trade-off  

---
