# 🧠 Self-Pruning Neural Network

This project implements a neural network that learns to prune its own weights during training using learnable gate parameters.

---

## 🚀 Key Idea

Each weight is associated with a gate:

- Gate ≈ 1 → weight active  
- Gate ≈ 0 → weight pruned  

We use L1 regularization to encourage sparsity.

---

## 📊 Results

| Lambda | Test Accuracy (%) | Sparsity (%) |
|--------|------------------|--------------|
| 1e-4   | 54.29            | 28.89        |
| 1e-3   | 54.19            | 29.07        |
| 1e-2   | 53.93            | 29.65        |

---

## 🔍 Observations

Despite increasing λ, sparsity remained relatively stable (~29%). This suggests that the model converged to a balance between accuracy and pruning.

---

## 📉 Gate Distribution

The model shows a bimodal distribution:
- Spike near 0 → pruned weights  
- Spike near 1 → important weights  

---

## ⚙️ How to Run

```bash
pip install -r requirements.txt
```

Run the notebook in Google Colab or Jupyter.

---

## 📌 Tech Stack
- PyTorch
- CIFAR-10
- Matplotlib
