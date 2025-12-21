# CIFAR-10 ONNX FastAPI Deployment

An end-to-end image classification project using PyTorch and ONNX, focused on deployment efficiency and real-world inference performance on CPU.

This project demonstrates how a trained deep learning model can be converted to ONNX format and deployed via a FastAPI backend, achieving significant inference speedup compared to native PyTorch execution.

---

## 🚀 Features

- CIFAR-10 image classification
- Custom CNN trained using PyTorch
- Model export from PyTorch to ONNX
- ONNX Runtime inference on CPU
- FastAPI backend for image upload and prediction
- SQLite database for inference logging
- Latency benchmarking (PyTorch vs ONNX)

---

## 🧠 Model & Dataset

- **Dataset:** CIFAR-10 (10 classes, 32×32 RGB images)
- **Model:** Simple CNN (2 convolutional layers + fully connected layers)
- **Training:** 5 epochs on CPU
- **Inference:** Batch size = 1 (deployment-oriented)

---

## ⚡ Performance Benchmark (CPU)

| Model | Mean Latency (ms) | Std (ms) | Speedup |
|-----|------------------|----------|---------|
| PyTorch | 0.429 | 0.504 | 1× |
| ONNX Runtime | 0.150 | 0.364 | **2.86×** |

ONNX Runtime achieves approximately **2.86× faster inference** compared to PyTorch on CPU.
