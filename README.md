# Suryaansh Prithvijit Singh

**Founder @ [AirBorne](https://airbornehrs.in)** · AI Researcher & Systems Software Engineer  
*Bengaluru, India* · [LinkedIn](https://www.linkedin.com/in/suryaansh-prithvijit-singh/) · [Hugging Face (@Ultron28)](https://huggingface.co/Ultron28) · [X (@Suryaansh07)](https://twitter.com/Suryaansh07) · [connect.singha@gmail.com](mailto:connect.singha@gmail.com)

---

I build and research deep learning systems from mathematical first principles—specializing in billion-parameter time-series foundation models, continual learning under severe distribution shift, dependency-free neural engines in C/NumPy, and high-throughput production architectures.

### 🔬 Selected Research & Open-Source Architectures

<div align="center">
  <img src="assets/architectures.gif" width="100%" alt="Neural & Systems Architecture Schematics" />
</div>

<br/>

* **[ohlcv-transformer](https://github.com/Ultron09/ohlcv-transformer)** — **1.189B-parameter Multi-Scale Financial Conformer** (`RevIN` + Inception conv stem + 24-layer `GQA` / `RoPE` / `SwiGLU`) pre-trained on 90GB of 1-minute US equity OHLCV bars (`2010–2023`) via constant-memory Parquet streaming, with `float64` continual walk-forward drift geometry and non-overlapping execution economics ([Zenodo DOI: 10.5281/zenodo.23466965](https://doi.org/10.5281/zenodo.23466965) · [HF Weights](https://huggingface.co/Ultron28/ohlcv-transformer)).
* **[Numpy-Transformer](https://github.com/Ultron09/Numpy-Transformer)** — Autoregressive GPT implemented **100% in pure NumPy from scratch** with handwritten analytical backpropagation, RoPE/GQA, SwiGLU, KV-cached decoding, and custom Adam (zero framework dependencies).
* **[Vision-Transformer-Diffusion](https://github.com/Ultron09/Vision-transformer-diffusion)** — Minimal ViT + DDPM diffusion pipeline built from scratch in pure NumPy featuring a ViT-UNet backbone, learnable positional embeddings, and AdaLN time conditioning.
* **[C_Language_model](https://github.com/Ultron09/C_Language_model)** — Dependency-free Transformer language model implemented entirely from scratch in **pure ANSI C** with manual multi-head causal attention and memory management.
* **[Numpy-Cnn](https://github.com/Ultron09/Numpy-Cnn)** — Modular convolutional deep learning engine in pure NumPy supporting 15+ layer primitives, 8 activations, and 6 optimizers.
* **ANTARA Continual MoE & Limit Order Book (`MSOPT` / `LOB`)** *(Private Research Testbeds)* — Dual-system Orthogonal Gradient Descent (OGD) & RGW continual Mixture-of-Experts benchmarked on Split CIFAR-100 (`10×10` sequential tasks, zero raw rehearsal) alongside high-frequency Limit Order Book microstructure models.

### 🧩 Upstream Open-Source Contributions

* **[openai/codex-security](https://github.com/openai/codex-security/pull/951)** *(Merged)* — Deduplicated string-form `openQuestions` state during workbench result merging.
* **[pytorch/pytorch](https://github.com/pytorch/pytorch/pulls?q=is%3Apr+author%3AUltron09)** — TorchInductor & C++/ATen compiler fixes covering boolean view bitwise copy corruption ([#197405](https://github.com/pytorch/pytorch/pull/197405)), in-place complex foreach/SGD lowering ([#197402](https://github.com/pytorch/pytorch/pull/197402)), and fail-closed `nv_universal_gemm` import guards ([#197865](https://github.com/pytorch/pytorch/pull/197865)).
* **[run-llama/llama_index](https://github.com/run-llama/llama_index/pull/23091)** — Priority-ordered memory block truncation in core agent `Memory`.

### 🛠️ Core Stack

* **Systems & Languages:** C, C++, Python, TypeScript, CUDA, Linux, Bash
* **Machine Learning:** PyTorch, NumPy, JAX / Flax, Hugging Face, OpenCV, Scikit-Learn
* **Infrastructure & Backend:** Docker, Redis, Next.js, Node.js, PostgreSQL, Prisma, Cloudflare Workers

<br/>

<div align="center">
  <img src="assets/tech-marquee.svg" width="100%" alt="Tech Stack Marquee" />
</div>

---

<div align="center">
  <a href="https://github.com/Ultron09">
    <img src="https://streak-stats.demolab.com/?user=Ultron09&theme=tokyonight&hide_border=true&border_radius=8" alt="Suryaansh's GitHub Streak" />
  </a>
</div>
