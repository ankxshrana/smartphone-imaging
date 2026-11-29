# Technology Evaluation and Decision Framework for Smartphone Imaging Quality (SIQ-EDF)

An open, reproducible Python and Google Colab pipeline for controlled photo and video capture, objective Image Quality Assessment (IQA), classical and learning-based image enhancement, and multi-criteria technology selection using the **Analytic Hierarchy Process (AHP)** and cost-versus-quality analysis[cite: 2, 11, 17, 36].

**Course:** Image and Video Processing (End-Semester Evaluation, November 2026)  
**Author:** Ankush Rana (`2025010012`), MCA Second Year, Computer Science and Engineering Department, Thapar Institute of Engineering and Technology (TIET)[cite: 1]  
**Mentor:** Dr. Abhishek Kesarwani, Assistant Professor[cite: 1]

---

## Overview

Published smartphone camera comparisons often rely on subjective impressions, uncontrolled scenes, or non-reproducible tests, and rarely translate technical measurements into a cost-aware selection decision[cite: 2, 11, 12]. **SIQ-EDF** benchmarks smartphone imaging systems (evaluated with an Android smartphone—such as Galaxy M14 5G—and an Apple iPhone 17) across standardized photo and video scenes, quantifies enhancement gains on degraded captures, and ranks devices across use-case profiles while accounting for price and weight sensitivity[cite: 2, 11, 12, 20, 36].

### Key Capabilities
* **Controlled Capture & Ingestion:** Organizes photo and video captures by device, scene (`S1`–`S7`), and repetition, extracting EXIF metadata (camera model, exposure time, ISO, focal length, resolution) and normalizing orientation and sRGB colour space[cite: 11, 18, 20, 26, 36].
* **Objective Quality Metrics Engine:**
  * **No-Reference IQA (NR-IQA):** BRISQUE, NIQE, and PIQE[cite: 2, 11, 36].
  * **Handcrafted Image Metrics:** Variance of Laplacian and Tenengrad sharpness, Immerkaer noise ($\sigma$), RMS contrast, Hasler–Süsstrunk colourfulness, luminance dynamic range ($p_{99} - p_1$), shadow/highlight clipping percentages, and CIEDE2000 ($\Delta E_{00}$) colour difference against reference patches[cite: 11, 16, 20, 21, 36].
  * **Video Temporal Metrics:** Frame sampling, temporal flicker (standard deviation of mean frame luminance over time), and optical-flow-based motion stability jitter (Farnebäck flow)[cite: 11, 20, 21].
* **Enhancement & Verification:** Evaluates gray-world white balance, adaptive gamma correction, CIELAB L-channel CLAHE, non-local-means denoising, unsharp masking, the full classical chain, and a lightweight **Zero-DCE** low-light curve-estimation model—verified via **PSNR** and **SSIM** on synthetically degraded images and NR metrics on real weak/low-light captures[cite: 2, 16, 21, 36].
* **AHP Decision & Cost Framework:** Min–max normalizes metrics onto a $[0, 1]$ benefit scale, derives criterion weights via AHP pairwise comparison with Consistency Ratio ($CR < 0.10$) validation, computes weighted quality scores $S(d)$ and quality-per-cost ratios $Q(d) = S_{\text{quality}}(d) / \text{Price}(d)$ across use-case profiles (*casual/social*, *content creation*, *documentation/professional*), and runs weight-perturbation sensitivity analysis[cite: 2, 20, 21, 22, 28].
* **Reproducible Reporting:** Exports CSV tables (`photo_metrics_per_image.csv`, `table_device_comparison.csv`, `table_per_scene.csv`, `table_enhancement_PSNR_SSIM.csv`, `table_enhancement_real_captures.csv`) and summary plots[cite: 18, 36].

---

## Scene Protocol (`S1`–`S7`)

Captures are taken from a fixed tripod position with default native camera settings (3 repetitions per condition; video standardized at `1080p/30 fps` in the protocol)[cite: 20, 26]:

| Scene ID | Scene / Condition | Primary Attribute Tested | Media | Repetitions |
| :--- | :--- | :--- | :--- | :--- |
| `S1` | Resolution chart | Sharpness, spatial resolution | Photo | 3 |
| `S2` | Colour chart | Colour accuracy ($\Delta E_{00}$) | Photo | 3 |
| `S3` | Indoor, graded illumination | Noise, low-light performance | Photo | 3 per level |
| `S4` | Backlit high-contrast | Dynamic range, highlight/shadow clipping | Photo | 3 |
| `S5` | Outdoor detail | Overall daylight quality | Photo | 3 |
| `S6` | Moving subject | Video stability, motion blur | Video | 3 |
| `S7` | Static scene | Temporal flicker, temporal noise | Video | 3 |

*(Tip: Naming image files with a scene prefix such as `S1_01.jpg` or `S3_lowlight_02.jpg` automatically tags the scene in the notebook pipeline; files without an underscore default to `general`.)*

---

## Pipeline Architecture & Modules

```text
Data Acquisition (Android & iPhone 17, Photos + Videos)
       │
       ▼
Preprocessing & Ingestion (EXIF logging, EXIF transpose, sRGB resize, frame sampling)
       │
       ├──► Quality Metrics Engine (BRISQUE, NIQE, PIQE, sharpness, noise, contrast, colour, ΔE, video)
       │           │
       │           ▼
       │     Metric Tables (CSV / pandas) ──► AHP Decision Framework & Cost/Sensitivity Analysis
       │                                               │
       └──► Enhancement Module ────────────────────────┼──► Report & Plot Generator
            (Gamma, CLAHE, NLM, Unsharp, Zero-DCE)     │
                    │                                  │
                    └──► Before/After & PSNR/SSIM ─────┘
