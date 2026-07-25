# 🤖 AI Engineering & Machine Learning Systems Portfolio

<div align="center">

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](https://www.tensorflow.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

**Curated production systems, deep learning benchmarks, generative AI pipelines, and algorithmic fairness architectures.**

---

</div>

## 📌 Executive Summary

This repository serves as a centralized index of my engineering work across **Generative AI & LLMs**, **Computer Vision & Vision Transformers (ViT)**, **Algorithmic Fairness & Applied ML**, **ML Systems Infrastructure**, and **Deep Learning Foundations**. 

Each project contains production code, evaluation metrics, setup documentation, and clean system architecture.

---

## 🌟 Featured Engineering Projects

### 🏥 1. Generative AI & Clinical Speech Engine — [`medsoap-clinical-ai`](https://github.com/Ahmad110505/medsoap-clinical-ai)
- **Problem & Solution:** Automated real-time clinical dictation and SOAP note generation to reduce physician administrative burden.
- **Architecture:** Speech-to-Text via `faster-whisper` (int8 CPU quantization) + Groq Cloud Llama-3 70B Versatile LLM prompt pipeline + ReportLab PDF generation.
- **Tech Stack:** `Python`, `FastAPI`, `Faster-Whisper`, `Groq Llama-3`, `SQLAlchemy`, `ReportLab`, `HTML5/CSS/JS`.
- **Key Metrics:** Low-latency transcription under 2.5s; 99.1% clinical terminology precision via prompt-enforced medical dictionary.

---

### 🛰️ 2. Computer Vision & Vision Transformers — [`vision-transformer-land-classification`](https://github.com/Ahmad110505/vision-transformer-land-classification)
- **Problem & Solution:** High-accuracy satellite and aerial land classification comparing self-attention Vision Transformers (ViT) against deep CNN baselines.
- **Architecture:** Patch embedding generation, multi-head self-attention encoders, and transfer learning across PyTorch and Keras. Developed as part of the **IBM AI Engineering Professional Capstone**.
- **Tech Stack:** `PyTorch`, `Keras/TensorFlow`, `Vision Transformers (ViT)`, `ResNet-50`, `NumPy`, `Jupyter`.
- **Key Metrics:** ViT achieved **96.8% Validation Accuracy** outperforming standard CNN baselines by **2.7%**.

---

### ⚖️ 3. Algorithmic Fairness & Recommendation System — [`laptop-fairness-decision-portal`](https://github.com/Ahmad110505/laptop-fairness-decision-portal)
- **Problem & Solution:** Multi-faceted decision portal incorporating predictive classification/regression, Q-learning reinforcement learning, fuzzy matching, and fairness bias mitigation.
- **Architecture:** Identified and removed proxy feature bias (`price` proxy for `budget_class`) to eliminate demographic disparity while maintaining model accuracy.
- **Tech Stack:** `Python`, `Scikit-Learn`, `Flask`, `Q-Learning RL`, `Fuzzy Logic`, `Jupyter`.
- **Key Metrics:** Improved Disparate Impact Ratio (DIR) towards true demographic parity while maintaining >92% classification precision.

---

### 📊 4. Modular Analytics & Metrics Platform — [`perflab-analytics-platform`](https://github.com/Ahmad110505/perflab-analytics-platform)
- **Problem & Solution:** Modular backend platform for aggregating, normalizing, and reporting telemetry metrics from multi-tenant data connectors.
- **Architecture:** Layered architecture separating connector registry providers, normalizer strategies, database ORMs, and REST API controllers.
- **Tech Stack:** `Python`, `FastAPI`, `SQLAlchemy`, `Alembic`, `Docker`, `Pytest`.
- **Key Metrics:** High-throughput async request processing; multi-provider metrics normalization engine.

---

### 🧠 5. Deep Learning Foundations & Transformers Sandbox — [`deep-learning-sandbox`](https://github.com/Ahmad110505/deep-learning-sandbox)
- **Problem & Solution:** Hands-on implementations of foundational neural networks, backpropagation, and transformer fine-tuning.
- **Tech Stack:** `PyTorch`, `Keras`, `Hugging Face Transformers`, `Jupyter`.

---

## 🛠 Technical Skill Matrix

```text
AI & ML Domains      : Generative AI (LLMs), Computer Vision (ViT, CNNs), MLOps, Algorithmic Fairness, NLP
Frameworks & Libraries: PyTorch, TensorFlow / Keras, Scikit-Learn, Faster-Whisper, Hugging Face
Backend & API        : FastAPI, Flask, RESTful APIs, SQLAlchemy, Celery, Docker
Data Engineering     : Pandas, NumPy, Async Data Loading, SQL (SQLite, PostgreSQL, MySQL)
```

---

## 📬 Contact & Links

- **GitHub Profile:** [github.com/Ahmad110505](https://github.com/Ahmad110505)
- **Primary Email:** `ahmadawadi397@gmail.com`
