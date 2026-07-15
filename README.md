# ELAST-Net

本仓库目前用于展示论文 **ELAST-Net: Efficient Local–Sparse Attention Network for Single Image Rain Removal** 的单幅图像去雨效果。

> 当前仓库为结果展示仓库，仅包含示例图像、对比结果和项目说明。
> 模型结构、训练代码、推理代码及完整配置将在论文录用或正式发表后公开。

---

## 🔍 任务简介

单幅图像去雨（Single Image Deraining）旨在从含有雨条纹的图像中恢复清晰背景。雨条纹通常具有细长、方向性明显、空间分布不均匀等特点，并容易与背景边缘和高频纹理发生混淆，因此去雨模型需要在抑制雨纹的同时尽可能保留图像结构与细节。

该任务可服务于自动驾驶、交通监控、户外视觉感知和图像预处理等应用场景。

---

## 🧠 模型概览

ELAST-Net是一种面向单幅图像去雨的参数紧凑型残差雨层估计网络。网络直接预测雨层，并通过减法重建得到清晰图像：

\[
\hat{R}=f_{\theta}(x), \qquad
\hat{y}=\operatorname{clip}(x-\hat{R},0,1),
\]

其中，\(x\)表示输入雨图，\(\hat{R}\)表示预测雨层，\(\hat{y}\)表示恢复结果。

ELAST-Net主要由以下设计组成：

- **Efficient Local Attention（ELA）**  
  ELA分别提取水平方向和垂直方向的轴向描述符，并采用逐通道一维深度卷积、归一化和门控操作进行方向调制。两个方向门控通过乘法进行耦合，用于强调同时得到水平和垂直描述符支持的局部响应。ELA不计算轴向token之间的成对自注意力。

- **Low-Resolution Windowed Transformer（LRT）**  
  LRT首先将特征映射到压缩的通道—空间瓶颈，再在固定的非重叠窗口内执行多头自注意力。由于注意力仅发生在下采样特征的局部窗口中，计算不需要覆盖完整高分辨率特征图。

- **深度可分离卷积主干**  
  RainNetwork在局部特征提取过程中使用深度可分离卷积，以减少卷积主干的参数量，并与ELA和LRT形成互补。

- **残差雨层估计**  
  网络预测雨层而非直接回归清晰图像，使模型能够集中学习与雨退化相关的结构。

---

## 🧩 关于“Sparse”的准确说明

ELAST-Net名称中的“Sparse”描述的是LRT在**整幅特征图注意力矩阵层面**形成的块稀疏结构。

具体而言：

- 每个query只与其所在的固定非重叠窗口内的tokens进行交互；
- 每个窗口内部采用普通的dense multi-head self-attention；
- 将所有窗口放回整幅特征图后，整体注意力矩阵呈block-diagonal结构，因此可视为block-sparse attention；
- 当前设计不在单个窗口内部执行token-level top-\(k\)筛选；
- 当前设计不包含显式的跨窗口、全图或全局token交互。

因此，LRT更准确的定位是：

> 在压缩特征的非重叠窗口内进行低分辨率区域上下文建模，而不是全局注意力或跨窗口长程依赖建模。

---

## 📊 模型规模与实验结果

ELAST-Net包含约 **8.83M参数**。

在论文采用的复杂度统计设置下，对于\(256\times256\)输入，模型计算量约为 **156.42G FLOPs**。ELAST-Net的主要复杂度优势是参数量较小；其FLOPs并不是所有对比方法中最低的。

在多个合成与真实雨图数据集上的实验表明，ELAST-Net能够取得具有竞争力的去雨结果。例如，在Rain200L数据集上，模型获得：

- **PSNR：40.70 dB**
- **SSIM：0.994**

ELAST-Net并未在所有数据集和指标上取得最佳结果，其主要特点是在相对紧凑的参数规模下结合局部方向调制与压缩窗口上下文建模。

---

## 📸 效果展示

更多输入图像、恢复结果和视觉对比可见：

- [`results/`](./results)
- [`comparisons/`](./comparisons)

### 示例1

输入雨图与ELAST-Net恢复结果：

![case1](./comparisons/case_01_compare.png)

### 示例2

![case2](./comparisons/case_02_compare.png)

---

## 📂 当前仓库内容

- `results/`：部分输入雨图与ELAST-Net恢复结果；
- `comparisons/`：输入图像与恢复结果的拼接对比；
- `README.md`：项目与模型说明；
- `LICENSE`：许可证说明。

当前仓库暂不包含：

- 模型结构代码；
- 训练代码；
- 推理代码；
- 配置文件；
- 预训练权重；
- FLOP统计脚本；
- 数据集处理脚本。

上述内容将在论文录用或正式发表后补充。

---

## 📖 Citation

论文正式发表后，BibTeX引用信息将在此处更新。

```bibtex
@article{lin2026elast,
  title   = {ELAST-Net: Efficient Local--Sparse Attention Network for Single Image Rain Removal},
  author  = {Lin, Sen and Hou, Yonghui and Yin, Mingjie},
  journal = {Pattern Recognition Letters},
  year    = {2026}
}
