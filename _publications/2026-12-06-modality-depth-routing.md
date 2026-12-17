---
title: "[NeurIPS 2026] 🚩 Modality-Depth Routing for Visual Reasoning in VLM Post-Training"
collection: publications
category: conferences
permalink: /publication/2026-12-06-modality-depth-routing
excerpt: 'Visual Reasoning, VLM Post-Training, Generic Visual Instruction Data, Modality-Depth Routing, Modality-Depth Attention, Input-Dependent Depth Allocation'
date: 2026-12-06
venue: 'NeurIPS'
paperurl: 'https://neurips.cc/virtual/2026/poster/150494'
bibtexurl: # empty
citation: # empty
slidesurl: # empty
---

arXiv [https://arxiv.org/abs/2612.26203](https://arxiv.org/abs/2612.26203)

NeurIPS 2026 [会议页面](https://neurips.cc/virtual/2026/poster/150494)

## 1. 关键词 (Keywords)

* Visual Reasoning / 视觉推理
* VLM Post-Training / 视觉语言模型后训练
* Modality-Depth Routing / 模态深度路由
* Modality-Depth Attention (MDA) / 模态深度注意力

## 2. 背景与动机 (Background & Motivation)

### 问题定义

假设一张折线图标出了某家店 1 至 3 月的销量，分别为 10、14、16 件。看同一张图，可以问两个问题。

* **感知题**　“3 月卖了多少件？”找到 3 月的数据点，读出 16 即可。
* **推理题**　“哪个月的销量比上月增加最多？”2 月多卖了 4 件，3 月只多卖了 2 件，答案是 2 月。

如果只看折线的最高点，第二题就会误选 3 月。答对它既要保留图中的具体数值，又要理解题目要求比较的是增量。**只用通用视觉指令做后训练，能否让模型学会根据问题调用不同层的信息？**

### 研究动机

图 1 展示了常规监督微调（SFT）后的两个变化。Qwen3-VL-2B 最深层的图文表征变得更相似，跨模态相似度指标 CKA 从 0.286 升至 0.321。同时，感知题和推理题对深浅层信息的依赖也趋于相似。

<p align="center">
  <img src="/images/papers/2026-modality-depth-routing/fig1.jpg" alt="图 1，常规残差与 MDA 的结构对比，以及微调前后图文相似度和深度路由的变化" width="100%">
</p>

论文将这种现象称为**模态与深度的同质化**。为此，模型需要能为图像和文字分别选择信息来源，并随问题改变各层的权重。

## 3. 核心方法 (Core Methodology)

### 按模态查询，按深度加权

**模态深度注意力（MDA）** 在主干网络旁增加一条分支。以 Qwen3-VL-2B 为例，模型将连续的 28 层分成 4 组，每组 7 层。每组结束时，MDA 执行三步。

1. **分别生成查询**。对图像和文字各自的隐藏状态取平均，再用两套独立的低秩投影生成查询向量。
2. **汇总各组信息**。对每个位置，用对应模态的查询给当前组和之前各组的输出打分，沿深度方向加权求和。
3. **调节融合比例**。每组为图像和文字各设一个可学习的门控，决定将多少跨层信息混入当前输出。训练初期门控值较小，模型主要沿用原有表征。

<p align="center">
  <img src="/images/papers/2026-modality-depth-routing/mda.svg" alt="第 21 层之后，图像和文字各自查询第 7、14、21 层的输出，经门控融合后进入下一组" width="100%">
</p>

上图以第 3 组为例。此时可以调用第 7、14、21 层的输出。图像和文字各自加权，再与第 21 层的表示融合，按原位置合并后送入下一组（[论文第 2.2 节](https://arxiv.org/pdf/2612.26203#page=4)）。

### 从读数到比较增量

回到折线图，把“3 月卖了多少件”换成“哪个月销量增加最多”，文字查询就会随之改变。模型可以给不同深度的文本信息重新分配权重，同时用独立的图像查询保留读数所需的细节。两道题都会经过全部 28 层。

## 4. 数据与实验设计 (Dataset & Experimental Design)

### 训练与评测设置

主实验在 Qwen3-VL-2B 上进行。各微调方法都用 LLaVA-instruct-mix-VSFT 的 25.9 万条通用视觉指令训练一轮，没有额外标注推理步骤。MDA 在 LoRA 微调基础上增加约 105 万个参数，占主干参数量的 0.05%。

评测要求模型直接给出简短答案，分别计算两组基准的平均分。

* **视觉推理**　MMMU、MathVista、MMStar
* **视觉感知**　POPE、AI2D、TextVQA

## 5. 实验结果与分析 (Results & Analysis)

### 主要结果

<p align="center">
  <img src="/images/papers/2026-modality-depth-routing/tab1.jpg" alt="表 1，Qwen3-VL-2B 在不同微调方法下的推理、感知均分和六项基准得分" width="100%">
</p>

表 1 中，常规 SFT 让 Qwen3-VL-2B 的推理均分从 47.3 升至 49.2，感知均分却从 80.9 降至 79.9。

换用 MDA 后，推理均分进一步升至 **53.1**，比常规 SFT 高 **3.9 分**。其中，MathVista 从 54.4 升至 61.3。感知均分回升到 80.3，仍比微调前低 0.6 分。

### 消融实验与深度分析

<p align="center">
  <img src="/images/papers/2026-modality-depth-routing/tab2.jpg" alt="表 2，共享图文查询、固定查询和改变路由方式对推理及感知得分的影响" width="100%">
</p>

表 2 分别检验了两种设计。让图文共享查询，推理均分降至 50.9。把查询固定下来，使其不随输入变化，均分降至 50.4。两项改动的影响主要集中在 MathVista。单看 MMMU，共享查询反而比完整的 MDA 高出 1.9 分。

<p align="center">
  <img src="/images/papers/2026-modality-depth-routing/fig2.jpg" alt="图 2，六个基准上深浅层对文本表征的贡献差异，每个点代表一个样本" width="100%">
</p>

加入 MDA 后，最深层的 CKA 回到 0.286。图 2 还显示，处理推理题时，深层对文本表征的贡献更大，处理感知题时深浅层贡献相对均衡。

### 换一个模型，提升来自哪里？

<p align="center">
  <img src="/images/papers/2026-modality-depth-routing/tab5.jpg" alt="表 5，Qwen3-VL-8B 与 LLaVA-OneVision-7B 在常规 SFT 和 MDA 下的推理表现" width="100%">
</p>

表 5 中，Qwen3-VL-8B 的推理均分从 64.9 升至 66.0，提升主要来自 MathVista（**+2.6 分**）。LLaVA-OneVision-7B 的均分从 54.8 升至 56.3，提升最大的是 MMMU（**+3.5 分**），MathVista 反而低了 0.2 分。

## 6. 总结与贡献 (Conclusion & Contribution)

### 主要结论

三个模型的推理均分都高于常规 SFT。在同时评测了感知能力的 Qwen3-VL-2B 上，MDA 还挽回了部分感知得分。

主结果来自单次实验。MMMU 仅保留单图题，且 MMMU 和 MathVista 都排除了开放题。用折线图的例子来说，评测关心模型能否答对“2 月”，至于它能否完整解释比较过程，还需要单独验证。

### 核心贡献

MDA 让图像和文字分别按需调用不同层的信息。即使训练数据里没有额外标注推理步骤，改变模型组合各层信息的方式，也能改善它在这组视觉推理任务上的表现。
