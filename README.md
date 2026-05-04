# SIREN: Reproduction, Ablation & Extension

> **Paper:** *Implicit Neural Representations with Periodic Activation Functions*
> Sitzmann et al., NeurIPS 2020 · [arXiv:2006.09661](https://arxiv.org/abs/2006.09661) · [Official Repo](https://github.com/vsitzmann/siren)

Deep Learning Project Report · Group ID09 · FAST-NUCES, Islamabad · April 2026

---

## 👥 Group Members

| Name | Roll No. |
|---|---|
| Valeena Afzal | 25I-8023 |
| Maryam Zafar | 25I-8033 |
| Laiba Noor | 25I-8035 |

**Instructor:** Dr. Zohair Ahmed · **Department:** AI & Data Science

---

## 📋 Project Overview

This project is a three-stage cumulative study of the SIREN framework:

| Stage | Description |
|---|---|
| **A1 — Paper Analysis** | Systematic review of architecture, baselines, limitations, and 3 proposed extensions |
| **A2 — Reproduction** | Full reproduction of all 6 SIREN experiments; 8 official-repo bugs documented and fixed |
| **A3 — Extension** | 4 novel modifications + PDE ablations + bonus brain MRI super-resolution experiment |

---

## 🧪 Experiments

### A2 — Reproduced Experiments

| Experiment | Result |
|---|---|
| Image fitting (5 models) | Model ranking matches paper exactly; SIREN leads at 40.37 dB |
| Audio fitting (Bach + Counting) | Bach MSE ≈ 0 (SIREN), matches paper within 1% |
| Video fitting (Bikes) | SIREN exceeds paper PSNR by +0.80 dB at only 1.8% of paper's steps |
| Poisson equation | Gradient supervision exceeds paper PSNR (33.56 vs. 32.91 dB) |
| Helmholtz equation | 96.9% loss reduction in 5K steps |
| Wave equation | 99.98% loss reduction in 5K steps |
| SDF (synthetic sphere) | Correctly satisfies Eikonal constraint \|∇Φ\| ≈ 1 |

### A3 — Novel Experiments

| Experiment | Key Finding |
|---|---|
| **CAOS-SIREN** (cosine-annealed ω₀) | Degrades PSNR by up to −20.78 dB; disrupts initialisation |
| **Fourier Frequency Loss (FFL)** | All λ values underperform baseline; FFT penalty conflicts with sine's implicit decomposition |
| **Gradient Supervision Loss** | Best at λ=0.01 (26.14 dB), still −14 dB below baseline |
| **H-SIREN** | Safe on simple tasks; collapses on SDF (Stanford Bunny) |
| **Helmholtz k-ablation** (k ∈ {1,5,20,50}) | 100% loss reduction at every frequency — new scientific finding |
| **Wave IC variation** | Gaussian pulse converges **3.6× faster** than sinusoidal IC |
| **Brain MRI SR (Bonus)** | SIREN reaches within 0.66 dB of bicubic without domain-specific modification |

---

## 🔧 Bug Fixes in Official Repository

Eight bugs were identified and fixed in the [official SIREN codebase](https://github.com/vsitzmann/siren):

1. Class rename typo in `utils.py`
2. `summary_fn()` consuming 13+ GB GPU (GitHub Issue #20)
3. `torchmeta` pip incompatibility with `torch >= 1.10`
4. Deprecated `skimage.measure.compare_ssim/compare_psnr` → `skimage.metrics.*`
5. Missing GT image argument in `partial()` call in `train_img.py`
6. FFmpeg/Windows DLL conflict
7. Stanford Thai Statue unavailable on Colab → replaced with trimesh synthetic sphere
8. Wave equation OOM → hidden units 512→256

---

## ⚙️ Setup

```bash
# Clone the official SIREN repo and apply our fixes
git clone https://github.com/vsitzmann/siren
cd siren

# Install dependencies
pip install torch==2.6.0 torchvision==0.21.0 numpy==2.0.2 \
    scikit-image==0.25.2 scikit-video==1.1.11 trimesh==3.22.0 \
    tensorboard==2.19.0
```

### Hardware Used

| Member | Platform | GPU | VRAM |
|---|---|---|---|
| Laiba | Colab | T4 | 14.56 GB |
| Valeena | Local/Conda | RTX 3050 | 4 GB |
| Maryam | Colab | T4 | 14.56 GB |

---

## 📊 Key Hyperparameters

| Experiment | Architecture | ω₀ | LR | Steps |
|---|---|---|---|---|
| Image | 5×256 | 30 | 1e-4 | 10K |
| Audio | 5×256 | 30 | 5e-5 | 9K |
| Video | 5×1024 | 30 | 1e-4 | 5K |
| Helmholtz | 4×256 | 30 | 1e-4 | 5K |
| Wave Eq. | 4×256 | 30 | 2e-5 | 5K |
| SDF | 4×256 | 30 | 2e-5 | 5K |
| MRI SR | 5×256 | 30 | 1e-4 | 5K |

---

## 💡 Key Insight

> All four proposed modifications (CAOS, FFL, Gradient Loss, H-SIREN) uniformly underperformed the baseline, revealing that **SIREN's strength is inseparable from its principled uniform initialisation and pure L2 objective**. Any modification that disrupts the activation distribution statistics degrades performance.

---

## 📁 Datasets

| Dataset | Used For |
|---|---|
| [BSDS500](https://www2.eecs.berkeley.edu/Research/Projects/CS/vision/grouping/resources.html) | Image fitting, Poisson |
| Bach Cello Suite / Counting clip | Audio fitting |
| Bikes sequence (scikit-video) | Video fitting |
| Trimesh synthetic sphere / Stanford Bunny | SDF (A2/A3) |
| [IXI Brain MRI](https://brain-development.org/ixi-dataset/) | Bonus SR experiment |

---

## 🔮 Future Work

- Derive a compatible initialisation for H-SIREN that preserves Eikonal statistics
- Investigate FFT-based pre-training for signal-adaptive ω₀ initialisation
- Extend MRI SR to 3D volumes across multiple subjects and scanners
- Apply k-robustness findings to 3D seismic full-waveform inversion
- Knowledge distillation to compress trained SIREN models for deployment

---

## 📚 Citation

```bibtex
@inproceedings{sitzmann2020siren,
  title     = {Implicit Neural Representations with Periodic Activation Functions},
  author    = {Sitzmann, Vincent and Martel, Julien N.P. and Bergman, Alexander W.
               and Lindell, David B. and Wetzstein, Gordon},
  booktitle = {Advances in Neural Information Processing Systems (NeurIPS)},
  volume    = {33},
  pages     = {7462--7473},
  year      = {2020}
}
```
