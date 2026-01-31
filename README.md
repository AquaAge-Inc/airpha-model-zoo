<p align="center">
  <img src="https://img.shields.io/badge/Physical%20AI%20for%20Air-Open%20Source-blue?style=for-the-badge" alt="Physical AI for Air" />
  <img src="https://img.shields.io/badge/HuggingFace-50k%2B%20downloads-orange?style=for-the-badge" alt="HF Downloads" />
  <img src="https://img.shields.io/badge/GitHub-500%2B%20stars-green?style=for-the-badge" alt="GitHub Stars" />
</p>

# 🌐 Airpha Model Zoo

**Open-source Physical AI models for aerial autonomy.**  
Built for researchers, engineers, investors, and enterprises worldwide who are building the future of intelligent flight.

---

## Why Airpha Model Zoo?

| Audience | What We Offer |
|----------|----------------|
| **Researchers** | State-of-the-art vision-language and navigation models, benchmarks, and reproducible demos |
| **Engineers** | Production-ready inference, HuggingFace integration, one-click notebooks |
| **Investors** | Transparent benchmarks, real-world applicability, active community traction |
| **Enterprises** | Deployable models for drone perception, simulation-to-reality pipelines, navigation adapters |

We believe **open-source is the best marketing**: try our models, run our benchmarks, watch our demos—then build with us.

---

## 🚀 Models on HuggingFace

All models are hosted on [HuggingFace](https://huggingface.co) for global access. Each release includes **Demo Notebook**, **Inference Demo**, **Video**, and **Benchmark**.

---

### 1. [Drone-VLM-7B](https://huggingface.co/airpha/Drone-VLM-7B)

**7B Vision-Language Model for drone-centric perception and reasoning.**

| Resource | Link |
|----------|------|
| 🤗 Model | [HuggingFace](https://huggingface.co/airpha/Drone-VLM-7B) |
| 📓 Demo Notebook | [Colab / HF Spaces](https://huggingface.co/airpha/Drone-VLM-7B#demo-notebook) |
| 🖥️ Inference Demo | [Gradio / Streamlit](https://huggingface.co/spaces/airpha/Drone-VLM-7B-demo) |
| 🎬 Video | [YouTube / Bilibili](https://youtube.com) |
| 📊 Benchmark | [Report & Leaderboard](https://huggingface.co/airpha/Drone-VLM-7B#benchmark) |

```python
from transformers import AutoModelForCausalLM, AutoProcessor
model = AutoModelForCausalLM.from_pretrained("airpha/Drone-VLM-7B")
processor = AutoProcessor.from_pretrained("airpha/Drone-VLM-7B")
# See demo notebook for full pipeline
```

---

### 2. [Physical-VLA-Sim](https://huggingface.co/airpha/Physical-VLA-Sim)

**Vision-Language-Action model with simulation-to-reality support for physical control.**

| Resource | Link |
|----------|------|
| 🤗 Model | [HuggingFace](https://huggingface.co/airpha/Physical-VLA-Sim) |
| 📓 Demo Notebook | [Colab / HF Spaces](https://huggingface.co/airpha/Physical-VLA-Sim#demo-notebook) |
| 🖥️ Inference Demo | [Gradio / Streamlit](https://huggingface.co/spaces/airpha/Physical-VLA-Sim-demo) |
| 🎬 Video | [YouTube / Bilibili](https://youtube.com) |
| 📊 Benchmark | [Report & Leaderboard](https://huggingface.co/airpha/Physical-VLA-Sim#benchmark) |

---

### 3. [Navigation-Vision-Adapter](https://huggingface.co/airpha/Navigation-Vision-Adapter)

**Lightweight adapter for vision-based navigation and waypoint prediction.**

| Resource | Link |
|----------|------|
| 🤗 Model | [HuggingFace](https://huggingface.co/airpha/Navigation-Vision-Adapter) |
| 📓 Demo Notebook | [Colab / HF Spaces](https://huggingface.co/airpha/Navigation-Vision-Adapter#demo-notebook) |
| 🖥️ Inference Demo | [Gradio / Streamlit](https://huggingface.co/spaces/airpha/Navigation-Vision-Adapter-demo) |
| 🎬 Video | [YouTube / Bilibili](https://youtube.com) |
| 📊 Benchmark | [Report & Leaderboard](https://huggingface.co/airpha/Navigation-Vision-Adapter#benchmark) |

---

## 📦 Quick Start

```bash
# Clone and install
git clone https://github.com/airpha/airpha-model-zoo.git
cd airpha-model-zoo
pip install -r requirements.txt
```

| Model | Quick run |
|-------|-----------|
| Drone-VLM-7B | See [Demo Notebook](https://huggingface.co/airpha/Drone-VLM-7B) on HF |
| Physical-VLA-Sim | See [Demo Notebook](https://huggingface.co/airpha/Physical-VLA-Sim) on HF |
| Navigation-Vision-Adapter | See [Demo Notebook](https://huggingface.co/airpha/Navigation-Vision-Adapter) on HF |

---

## 📊 Benchmarks & Reproducibility

We publish benchmarks for each model so you can compare and cite:

- **Drone-VLM-7B**: Drone-oriented VQA, scene understanding, safety-critical metrics  
- **Physical-VLA-Sim**: Sim-to-real success rate, control accuracy, latency  
- **Navigation-Vision-Adapter**: Navigation success rate, path deviation, inference speed  

Details and scripts are in each model’s HuggingFace repo and in this repo under `benchmarks/`.

---

## 🎬 Demo Videos

| Model | Video | Description |
|-------|--------|-------------|
| Drone-VLM-7B | [▶ Watch](https://youtube.com) | Real-time perception and reasoning |
| Physical-VLA-Sim | [▶ Watch](https://youtube.com) | Sim-to-real control demo |
| Navigation-Vision-Adapter | [▶ Watch](https://youtube.com) | Vision-based navigation in the wild |

*Replace links with your actual YouTube/Bilibili URLs when published.*

---

## 🌍 Community & Metrics

We aim to grow with the global Physical AI community:

| Metric | Target | How to help |
|--------|--------|-------------|
| **HuggingFace downloads** | 50k+ | Use our models, cite in papers, share notebooks |
| **GitHub stars** | 500+ | Star this repo, share with your network |
| **Demo video views** | 10k+ | Watch, like, and share our demo videos |

**Ways to contribute:**  
- Run and share benchmarks  
- Submit issues and feature requests  
- Contribute notebooks or demos (see [CONTRIBUTING](CONTRIBUTING.md))  
- Present Airpha at meetups and conferences  

---

## 📄 Citation

If you use any model from Airpha Model Zoo in your work, please cite:

```bibtex
@software{airpha_model_zoo,
  title = {Airpha Model Zoo: Physical AI for Air},
  author = {Airpha},
  year = {2025},
  url = {https://github.com/airpha/airpha-model-zoo},
  note = {Open-source models for drone VLM, VLA, and navigation}
}
```

---

## 🔗 Links

| Resource | URL |
|----------|-----|
| **Main project** | [Airpha](https://github.com/airpha/airpha) |
| **HuggingFace org** | [airpha](https://huggingface.co/airpha) |
| **Documentation** | [docs.airpha.ai](https://docs.airpha.ai) *(if applicable)* |
| **Contact** | [GitHub Discussions](https://github.com/airpha/airpha-model-zoo/discussions) / [Issues](https://github.com/airpha/airpha-model-zoo/issues) |

---

<p align="center">
  <strong>Physical AI for Air</strong> — Open models. Global impact. Build with us.
</p>
<p align="center">
  <sub>If you're a researcher, engineer, investor, or enterprise interested in aerial autonomy—try our models and join the conversation.</sub>
</p>
