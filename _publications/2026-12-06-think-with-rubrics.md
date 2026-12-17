---
title: "[NeurIPS 2026] 🚩 Think-with-Rubrics: From External Evaluator to Internal Reasoning Guidance"
collection: publications
category: conferences
permalink: /publication/2026-05-08-think-with-rubrics
excerpt: 'Instruction Following, Rubric-Guided Reasoning, Rubric-as-Reward, Self-Generated Rubrics, Reinforcement Learning, Self-Consistency'
date: 2026-12-06
venue: 'NeurIPS'
paperurl: 'https://neurips.cc/virtual/2026/poster/151335'
bibtexurl: # empty
citation: # empyty
slidesurl: # empyty
---

arXiv [https://arxiv.org/abs/2605.07461](https://arxiv.org/abs/2605.07461)

NeurIPS 2026 [会议页面](https://neurips.cc/virtual/2026/poster/151335)

## 1. 关键词 (Keywords)

* Instruction Following / 指令遵循
* Rubric-as-Reward / 量规奖励
* Rubric-Guided Reasoning / 量规引导推理
* Self-Generated Rubrics / 自生成量规
* Self-Consistency Reward / 自一致性奖励

## 2. 背景与动机 (Background & Motivation)

### 问题定义

用户想写一篇关于大学生活的反思文章，请模型给几条建议。回答要用英文，所有单词都要大写，全文不超过 30 个词。

图 1 展示了一个常见的失误。模型在推理时逐项检查了语言、大小写和长度，认为自己全部达标。实际回答却有 42 个词，还混用了大小写。**模型明明知道要求，为什么写答案时又违反了它们？**

<p align="center">
  <img src="/images/papers/2026-think-with-rubrics/fig1.jpg" alt="图 1，自由推理和先列评分标准两种方式对同一道写作题的回答" width="85%">
</p>

### 研究动机

Rubric-as-Reward 把用户要求拆成一组可单独检查的评分标准，称为量规（rubric）。训练时，验证器等模型写完回答，再按量规打分。

Think-with-Rubrics 把列标准这一步提前到写答案之前。这样可以分别检查两个问题。模型有没有漏掉重要要求？它能不能做到自己列出的每一条？

## 3. 核心方法 (Core Methodology)

### 先生成量规，再生成答案

面对同一条指令，模型先生成两类标准，然后结合原始问题和这些标准作答。

* **硬性要求**可以逐条判断。上例中，除了语言、大小写和字数，用户要的是写作建议，直接代写一段大学回忆也算偏题。
* **质量原则**描述什么样的回答更好。例如，建议要简洁，能帮助读者开始构思。

<p align="center">
  <img src="/images/papers/2026-think-with-rubrics/fig2.jpg" alt="图 2，先以监督微调学习生成量规和回答，再用两套量规计算强化学习奖励" width="100%">
</p>

### 两套标准如何共同打分？

训练时，专门训练的验证器用两套量规检查**同一份回答**。按论文的[混合奖励设置](https://arxiv.org/html/2605.07461v2#S4.SS1.p5)，得分由三部分组成。

1. **参考量规占 30%**。如果模型忘了列出“全部大写”，数据集里的参考标准仍能发现回答中的小写字母。
2. **自生成量规占 50%**。如果模型写下“不超过 30 个词”却又超长，就会丢分。
3. **格式和条目数量占 20%**。模型需要把量规和回答分开，并避免只列少数容易满足的条件。

验证器检查的是回答能否逐项达标。模型列出的标准可以有不同措辞，无需复述参考量规。

## 4. 数据与实验设计 (Dataset & Experimental Design)

### 训练设置

主实验使用 Qwen3-8B-Base 和 OpenRubrics。训练分两步，先让模型学会列出量规再回答，再根据回答满足了哪些要求来给分。

<p align="center">
  <img src="/images/papers/2026-think-with-rubrics/tables/tab10-11.jpg" alt="表 10 和表 11，监督微调和 DAPO 强化学习的训练参数" width="100%">
</p>

按表 10 的设置，模型先用 5,000 条示例做 3 轮监督微调。表 11 给出了随后 120 步 DAPO 训练的设置。每步从独立的 2.7 万条训练样本中抽取 32 条指令，每条生成 8 个候选回答。

### 对照与评测

论文将先自由推理再回答的 Rubric-as-Reward 作为对照，比较仅用参考量规、仅用自生成量规和混合奖励三种训练方式。主指标取 IFEval 和 IFBench 的严格整题准确率与 InfoBench 得分的平均值。严格整题评测中，漏掉一条硬性要求就可能丢掉整题的分数。

## 5. 实验结果与分析 (Results & Analysis)

### 混合奖励在哪些任务上有效？

<p align="center">
  <img src="/images/papers/2026-think-with-rubrics/tab1.jpg" alt="表 1，Qwen3-8B-Base 在 IFEval、IFBench 和 InfoBench 上的对比" width="100%">
</p>

表 1 中，先自由推理再回答的对照组均分为 54.01。改为先列量规再回答，并使用混合奖励，三项均分升至 **57.88**。其中 IFEval 和 InfoBench 得分最高，IFBench 的整题准确率则以仅用自生成量规最高。

<p align="center">
  <img src="/images/papers/2026-think-with-rubrics/tables/tab2.jpg" alt="表 2，Qwen3-8B 在 WildBench、EvalAgent 和 AgentIF 上的开放式任务结果" width="100%">
</p>

表 2 中，与同一对照组相比，混合奖励将 WildBench 的评分从 3.57 提高到 4.76，EvalAgent 的专家标准满足率从 39.95% 提高到 **50.12%**。在 AgentIF 上，仅用自生成量规表现更好。

### 列出的标准能帮别人评分吗？

<p align="center">
  <img src="/images/papers/2026-think-with-rubrics/tables/tab3.jpg" alt="表 3，Qwen3-8B 使用不同模型生成的量规在 RewardBench-2 上评分的准确率" width="100%">
</p>

表 3 把生成的量规交给另一个模型 Qwen3-8B，让它在 RewardBench-2 上判断哪个回答更好。仅用参考量规训练时，评分的宏平均准确率最高，达到 **74.55%**。

<p align="center">
  <img src="/images/papers/2026-think-with-rubrics/tables/tab4.jpg" alt="表 4，EvalAgent 上自生成量规与专家标准逐条匹配的精确率、召回率和 F1" width="510">
</p>

表 4 直接比较模型列出的要求与专家标准。仅用参考量规训练时，匹配 F1 也最高，为 52.1，混合奖励紧随其后，为 51.9。

### 能列出准确的要求，就能全部做到吗？

<p align="center">
  <img src="/images/papers/2026-think-with-rubrics/tables/tab5.jpg" alt="表 5，模型回答与自生成量规在 IFEval 和 IFBench 上的一致性得分" width="560">
</p>

表 5 检查模型能否遵守自己列出的要求。虽然混合奖励的匹配 F1 略低，但在 IFBench 上，回答与自身量规的一致性得分从仅用参考量规时的 75.12 升至 **77.82**。

<p align="center">
  <img src="/images/papers/2026-think-with-rubrics/tables/tab8.jpg" alt="表 8，去掉条目数量奖励后，模型列出的平均条目数与任务得分的变化" width="570">
</p>

表 8 中，去掉条目数量奖励后，模型在 EvalAgent 上平均只列出 4.5 条要求，原来是 8.3 条。专家标准满足率也从 50.12% 降至 45.62%，下降了 **4.5 个百分点**。

### 换成 4B 模型呢？

<p align="center">
  <img src="/images/papers/2026-think-with-rubrics/tables/tab7.jpg" alt="表 7，Qwen3-4B-Base 在 IFEval 与 IFBench 上的整题准确率和均分" width="640">
</p>

表 7 只比较 IFEval 和 IFBench 两项任务。在这两项上，4B 模型仅用自生成量规时的均分为 **43.21**，高于混合奖励的 41.48。

### 回到那道写作题

<p align="center">
  <img src="/images/papers/2026-think-with-rubrics/fig3.jpg" alt="图 3，写作建议示例中两种基线及 Think-with-Rubrics 的完整回答" width="90%">
</p>

图 3 中，模型先列出 4 条硬性要求和 2 条质量原则，再用 **16 个全大写的英文单词**给出建议。从提出问题、找出变化到分析原因和总结收获，回答同时满足了内容和形式要求。

## 6. 总结与贡献 (Conclusion & Contribution)

### 主要结论

参考量规帮助模型找准任务要求，自生成量规帮助模型落实这些要求。先写量规也会增加生成长度和等待时间。对于多轮对话和长篇创作，哪些标准值得提前列出、需要列多细，仍有待验证。

### 核心贡献

Think-with-Rubrics 把列出评分标准和生成答案放进同一次作答过程。通过分别检查标准的质量和回答的一致性，可以区分两种失败。模型可能从一开始就漏掉了字数限制，也可能写下了限制，却依然给出超长的回答。
