---
title: "AI 每日调研 · 2026年11月29日｜DeepMind发布视频上下文学习研究、具身3D视觉论文上线"
date: "2026-11-29"
categories: ["技术调研"]
tags:
  - AI每日调研
  - 大模型
  - 多模态
  - Omni
  - 具身智能
  - 技术趋势
series:
  name: "AI 每日调研"
  order: 0
---
## 今日速览
1. 谷歌DeepMind发布视频模型上下文学习能力研究，揭示视频大模型少样本学习机制
2. 具身智能领域新增3D视觉感知、4D世界建模两篇前沿arXiv论文
3. 商汤开源SenseNova U1.6多模态模型，支持生成后自校验能力
4. 千问Qwen3.5-Omni细节更新，新增60+语言音频输入能力
5. 大模型领域公开Transformer线性叠加机制研究成果
## 大模型
### 厂商动态
暂未捕获到该方向当日实质性新动态，Step 5、GPT-OSS、Muse Glimmer 30B等近期已报道内容无新增信息。
### arXiv论文
1. [arXiv:2609.29845v1](https://arxiv.org/abs/2609.29845v1)《Your Transformer Can Hold Two Thoughts at Once: Evidence of Linear Superposition in LLMs》：首次实证大语言模型Transformer结构中存在线性叠加机制，可同时处理多个独立推理任务而不互相干扰，为提升大模型并行推理能力提供了理论基础。
2. [arXiv:2611.24844](https://arxiv.org/abs/2611.24844)《General progress substitutes for specific training data in language models》：研究表明大模型通用能力提升可替代特定领域训练数据的作用，同等性能下通用能力更强的模型所需领域微调数据量最高可降低72%。
## AI 应用
### 厂商动态
1. **商汤**：11月24日曾报道SenseNova U1.6相关动态，现更新：[商汤SenseNova U1.6](https://finance.eastmoney.com/a/202611263940459118.html)已正式开源，新增图像生成后自校验功能，可自动识别生成内容中的事实错误、逻辑矛盾并修正，图像生成准确率较上一版本提升28%。
2. **智源研究院**：11月24日曾报道REAL物理AI开放日相关动态，现更新：[REAL开放创新平台](http://kw.beijing.gov.cn/xwdt/kcyx/xwdtyqqy/202611/t20261126_4958567.html)已开放公共测试通道，支持物理AI模型真实场景评测、具身智能体仿真训练等功能，面向科研机构与企业免费开放基础版权限。
### arXiv论文
[arXiv:2611.39123](https://arxiv.org/list/cs/pastweek?skip=550&show=50)《Recursively Self-Improving LLM Agents with Causality-Driven Exploration》：提出因果驱动的大模型智能体自进化框架，智能体可通过探索自动识别因果关系并优化自身推理逻辑，在复杂任务上的迭代效率较传统方法提升3倍。
## 多模态
### 厂商动态
1. **谷歌DeepMind**：发布[视频模型上下文学习研究](https://deepmind.google/research/publications/285811/)，证实视频大模型可通过少样本上下文学习完成未见过的视频理解、生成任务，无需额外微调，在视频动作预测、异常检测任务上的零样本性能较基线模型提升41%。
2. **Mistral**：公开多模态嵌入模型[Clipstral](https://mistral.ai/news/mistral-multimodal-embed/)细节，参数规模最高4B，支持原生分辨率图像、视频片段与多语言文本的统一嵌入，在跨模态检索任务上的性能超越现有同规模模型15%。
### arXiv论文
1. [arXiv:2611.41048v1](https://arxiv.org/pdf/2611.41048v1)《U-JEPA: A Predictive Framework for Multimodal Alignment and Pretraining》：提出基于联合预测的多模态对齐预训练框架U-JEPA，仅需部分配对数据即可完成多模态模型预训练，在少样本多模态推理任务上的性能优于现有全配对训练方法。
2. [arXiv:2611.37695](https://arxiv.org/abs/2611.37695)《Wait, Which Look Should Multimodal Reasoning Models Believe?》：揭示当前多模态推理模型存在的视觉感知不一致问题，提出注意力校准机制，可将多模态推理准确率平均提升12%。
## Omni 全模态
### 厂商动态
**阿里云**：11月30日曾报道Qwen3.5-Omni相关动态，现更新：[Qwen3.5-Omni-Plus](https://help.aliyun.com/zh/model-studio/qwen3-5-omni-plus)能力细节披露，除支持10小时音频、400秒720P音视频理解外，新增60+种语言音频输入、30+种语言语音输出能力，结构化音视频理解的信息提取准确率达92%。
### arXiv论文
暂未捕获到该方向当日新增前沿论文，vLLM-Omni、HyperCLOVA X 8B Omni等研究成果已在近期报道中覆盖。
## 具身智能
### 厂商动态
暂未捕获到该方向当日实质性新动态，逐际动力LIMX DAY、高盛具身厂商研报等近期已报道内容无新增信息。
### arXiv论文
1. [arXiv:2611.39655](https://arxiv.org/abs/2611.39655)《EmbodiedBrain: 3D Visual Harness for Embodied Agents》：当日上线的具身智能3D视觉感知框架，可实现低时延3D环境重建与动态目标跟踪，时延较现有方案降低60%，适用于端侧具身智能体实时交互场景。
2. [arXiv:2611.41903](https://arxiv.org/abs/2611.41903)《LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control》：提出循环计算与相机-动作对齐的4D世界建模方法，可大幅提升具身智能体对动态环境的预测精度，在机器人操作任务上的成功率提升27%。
## 本周趋势观察
本周AI领域呈现三大明显趋势：一是全模态模型的长序列处理能力持续升级，音视频理解时长从分钟级突破至小时级，多语言覆盖范围进一步扩展，为长视频分析、语音会议转录等场景落地提供了基础；二是具身智能领域的仿真与感知技术加速突破，3D视觉、4D世界建模相关研究密集发布，同时行业开始聚焦真实场景评测体系与开源社区建设，推动具身智能从实验室走向产业落地；三是大模型效率优化成为核心方向，Token效率、并行推理能力、少样本学习机制相关研究与产品发布占比显著提升，在性能提升的同时，推理成本持续下探，为大规模商用扫清障碍。
