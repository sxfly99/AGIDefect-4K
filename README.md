<div align="center">

# AGIDefect-4K

### A Richly Annotated Dataset for AI-Generated Image Defect Detection, Localization and Explanation

🎉 **Accepted by ACM Multimedia 2026**

Xiangfei Sheng<sup>&ast;</sup>, Weidong Zou<sup>&ast;</sup>, Tianjiao Gu, Zhichao Yang, Pengfei Chen, Leida Li<sup>&dagger;</sup>

Xidian University

[Project Page](https://welldky.github.io/AGIDefect-Homepage/)

<sup>&ast;</sup> Equal contribution &nbsp;&nbsp; <sup>&dagger;</sup> Corresponding author

</div>

![Overview of AGIDefect-4K](assets/fig1.png)

AGIDefect-4K is a richly annotated benchmark for comprehensive defect diagnosis in AI-generated images. It supports four closely related tasks: defect detection, pixel-level defect localization, textual defect explanation, and overall quality prediction.

## Abstract

Generative AI can now produce highly realistic images, yet current models still exhibit subtle but critical defects that undermine their reliability. While existing AI-generated image (AGI) evaluation benchmarks have made notable progress, comprehensive AGI defect diagnosis remains underexplored. To bridge this gap, we introduce **AGIDefect-4K**, a richly annotated dataset of **4,000** images from **15** state-of-the-art generative models spanning both open-source and closed-source systems. AGIDefect-4K features **hierarchical defect annotations**: (1) detection labels identifying whether defects exist, (2) pixel-level segmentation masks localizing defective regions, and (3) detailed textual explanations characterizing defect types and their perceptual impact. Each image is further annotated with an overall quality score. Building on this, we present **AGIDA** (**AGI D**efect **A**ssistant), a baseline framework leveraging Multimodal Large Language Models (MLLMs) for joint defect detection, localization, explanation, and quality prediction. Comprehensive benchmarking on AGIDefect-4K reveals that AGI defect understanding remains challenging, underscoring the value of this dataset for advancing this research direction.

## Highlights

- **4,000 images** from **15** open-source and proprietary models, including 3,000 defective and 1,000 flawless images.
- Hierarchical expert annotations for **detection, pixel-level localization, explanation, and quality assessment**.
- **AGIDA**, a unified MLLM-based baseline for joint defect diagnosis and quality prediction.

## Tasks

| Task | Annotation | Evaluation |
| --- | --- | --- |
| Defect detection | Binary defective/flawless label | AUC |
| Defect localization | Pixel-level segmentation mask | F1, GIoU, CIoU |
| Defect explanation | Detailed textual description | Completeness, preciseness |
| Quality prediction | Overall image quality score | PLCC, SRCC |

## Release Timeline

- **2026-07-11** - 🎉 Our paper was accepted by **ACM Multimedia 2026**. Repository initialized and project overview released.

Please watch this repository for release updates.
