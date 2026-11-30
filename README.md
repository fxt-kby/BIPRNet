<h2 align="center">
Polarization Image Dehazing: Data Synthesis and Bidirectional Intensity–Polarization Restoration
</h2>

## 📌 Overview

> ⚙️ This repository is being processed. Code, pretrained weights, and the PolHaze dataset will be released upon acceptance.

**Data:** Existing polarization dehazing datasets either rely on simplified synthesis assumptions or on small-scale controlled capture, which limits their realism and diversity and, in turn, the development of polarization-based dehazing methods. We construct **PolHaze**, a paired polarization haze dataset with 20,630 samples from 2,063 clear outdoor scenes.

**Method:** Existing methods still struggle to recover polarization information. Polarization itself is useful, since it carries physical cues beyond intensity and can support both haze removal and downstream vision tasks. We further explore how to restore polarization more faithfully, and how to use it more efficiently to guide image dehazing. **BIPRNet** is proposed for this purpose.

## 🔥 News

- **2026-11-30:** Video results are shown below the image results.
- **2026-10-12:** Repository initialized. Code and data will be released upon acceptance.

## 1. PolHaze

<p align="center">
  <img width="100%" src="figs/haze_synthesis.png">
</p>

## 2. BIPRNet

Results of BIPRNet on synthetic data and real data are shown below.

PolHaze test set:

<p align="center">
  <img width="100%" src="figs/synthetic.png">
</p>

Real haze:

<p align="center">
  <img width="100%" src="figs/real.png">
</p>

## 3. Video results

Each clip shows the hazy input on the left and the restored result on the right.

Polarization video:

<table>
<tr>
<td width="50%" align="center">Road driving</td>
<td width="50%" align="center">Campus road</td>
</tr>
<tr>
<td width="50%"><video src="https://github.com/user-attachments/assets/45e85d8c-7246-4c78-88f9-eb7488456498" width="100%" controls></video></td>
<td width="50%"><video src="https://github.com/user-attachments/assets/3d790166-2a3d-41e8-af7c-f0522bab6e24" width="100%" controls></video></td>
</tr>
</table>

Real RGB video, without polarization:

Hillside road

<p align="center">
  <video src="https://github.com/user-attachments/assets/5d181648-a655-46b4-b6f9-67b0fa8a4828" width="100%" controls></video>
</p>

Residential roads

<p align="center">
  <video src="https://github.com/user-attachments/assets/5fdcf461-80de-47c1-9032-6888bd7937ec" width="100%" controls></video>
</p>

Pine trail

<p align="center">
  <video src="https://github.com/user-attachments/assets/d70100de-d2cd-4ade-9ad2-867e5c149c28" width="100%" controls></video>
</p>

## 🚀 Code

To be released upon acceptance, in the same two parts.

### PolHaze

- Dataset download
- Sample format: four polarization angles, intensity, DoP, and AoP
- Synthesis pipeline

### BIPRNet

- Environment
- Pretrained weights
- Training and inference

```text
figs/        # figures
videos/      # video results
polhaze/     # dataset and synthesis
biprnet/     # network, training, and inference
```

## 📎 Citation

## 💡 Acknowledgments

We thank the authors of [DehazeFormer](https://github.com/IDKiro/DehazeFormer) and [Polarization-Aware Low-Light Image Enhancement](https://github.com/fourson/Polarization-Aware-Low-Light-Image-Enhancement) for their excellent work.

## ✉️ Contact

If you have any questions about this work, please feel free to contact us at [feixiaotong@tju.edu.cn](mailto:feixiaotong@tju.edu.cn).
