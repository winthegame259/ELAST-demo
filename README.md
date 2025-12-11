# ELAST-Net Demo

本仓库用于展示 **ELAST-Net（Efficient Local-Attention and Sparse Transformer Network）** 的单幅图像去雨效果。  
⚠️ 注意：本仓库**只包含效果图与对比可视化，不公开模型代码和训练权重**。

---

## 🔍 任务简介

单幅图像去雨（Single Image Deraining）旨在从带有雨条、雨雾的图像中恢复出清晰的无雨图像，对自动驾驶、监控安防、视觉前处理等应用具有重要意义。

---

## 🧠 模型概览（简要）

ELAST-Net 是一种轻量级混合注意力网络，在**细节恢复**与**全局一致性**之间寻求平衡，主要特点包括：

- 通过 **高效轴向局部注意力（ELA）** 放大取向一致的雨痕线索，同时保留高频细节；
- 在低分辨率空间使用 **窗口化稀疏 Transformer（top-k 注意力）** 捕获跨区域长程依赖；
- 在残差块中系统使用 **深度可分离卷积**，在约 **8.8M 参数量**下取得具有竞争力的 PSNR / SSIM 与感知质量。

在 Rain200L、Rain800、Rain1400 等数据集上，ELAST-Net 在轻量条件下取得了与现有方法相竞争的去雨性能（如在 Rain200L 上 PSNR ≈ 40.7 dB）。

> 由于后续论文规划，模型结构、训练代码与权重暂不公开。

---

## 📸 效果展示

更多原图与结果可见 [`results/`](./results) 与 [`comparisons/`](./comparisons) 目录。

### 示例 1

输入（雨天图像） vs 输出（ELAST-Net 去雨结果）：

![case1](./comparisons/case_01_compare.png)

### 示例 2

![case2](./comparisons/case_02_compare.png)

---

## 📂 本仓库内容

- `results/`：若干雨天输入与去雨结果图像；
- `comparisons/`：输入/输出的横向拼接对比图；
- `README.md`：简要说明；
- `LICENSE`：许可证说明。

---

## 📄 License

本仓库目前仅包含图片和文档，采用 **MIT License**。详见 [`LICENSE`](./LICENSE)。
