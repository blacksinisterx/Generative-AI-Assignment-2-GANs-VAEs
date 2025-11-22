## 🔬 Generative Modeling Ablation Study

This repository presents the code and analysis for a systematic experimental study of multiple generative model architectures across three distinct tasks: **Signature Generation, CIFAR-10 Image Synthesis, and Sketch-to-Face Translation.**

The study provides a comprehensive comparison of **VAEs, GANs, and Conditional GANs**, focusing on architectural variations, training stability techniques, and performance trade-offs.

The detailed findings, methodologies, and quantitative results are documented in the accompanying report: `IEEE_Conference_Template.pdf`.

***

### 🎯 Core Research Questions

| Question | Task | Architectures Examined | Key Focus |
| :--- | :--- | :--- | :--- |
| **Q1** | **Signature Generation** | VAE (3 variants), Simple GAN (3 variants) | Reconstruction Quality vs. Mode Coverage (KL Annealing) |
| **Q2** | **CIFAR-10 Image Synthesis** | Custom Similarity-Based GAN (3 variants) | Training Stabilization (Spectral Normalization, Gradient Penalty, Siamese Discriminator) |
| **Q3** | **Sketch-to-Face Translation** | Conditional GAN (U-Net + PatchGAN) | Multi-Component Loss Optimization ($L_1$, Perceptual, SSIM) |

***

### 📊 Key Results Highlights

* **VAE Superiority (Q1):** Initial VAEs produced **visually superior reconstructions** for structured data (signatures) compared to initial GAN variants.
* **Stability is Critical (Q2):** Implementing **Spectral Normalization** was essential for stabilizing the Similarity-GAN, boosting **Validation AUC from 67.4% to 93.5%**.
* **Conditional Success (Q3):** The Conditional GAN achieved photorealistic translation from sketches, with a final **SSIM = 0.730**.

***

### 📂 Repository Contents

All analysis and implementations are contained within the following Jupyter Notebooks:

| File Name | Description |
| :--- | :--- |
| `question_1_vae_simple_gan_restructured.ipynb` | **Final implementation** for Signature Generation (Q1). |
| `question_2_custom_gan_cifar10_restructured.ipynb` | **Final implementation** for Similarity-Based GAN on CIFAR-10 (Q2). |
| `question_3_conditional_gan_sketches_restructured_colab.ipynb` | **Final implementation** for Sketch-to-Face Translation (Q3). |
| `IEEE_Conference_Template.pdf` | **Project Report** containing the Abstract, full Methodology, Results Tables, and Discussion. |
| `Assignment#2 (1).pdf` | Original assignment specification. |

***

### 🏃‍♀️ Get Started

1.  Clone the repository.
2.  Review the `IEEE_Conference_Template.pdf` for in-depth analysis and findings.
3.  Execute the restructured notebooks to replicate the experiments and generate outputs.
