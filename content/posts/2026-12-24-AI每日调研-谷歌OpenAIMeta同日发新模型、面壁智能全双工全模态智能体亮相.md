---
title: "AI 每日调研 · 2026年12月24日｜谷歌/OpenAI/Meta同日发新模型、面壁智能全双工全模态智能体亮相"
date: "2026-12-24"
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
1. 谷歌、OpenAI、Meta同日发布三款新模型，覆盖中端通用、实时交互、端侧运行场景
2. 面壁智能发布新一代原生全双工全模态智能体，可实现实时多模态感知与行动
3. 大模型预训练、表征学习领域新增3篇arXiv前沿研究
4. 具身智能领域新增人形机器人控制、评测基准相关2篇arXiv论文
5. Omni全模态方向当日暂未捕获到新增实质性动态
## 大模型
### 厂商动态
1. 据[澎湃新闻](https://www.thepaper.cn/newsDetail_forward_34770031)报道，12月24日三大厂商同步发布新模型：
   - 谷歌推出中端通用大模型Gemini Helium，性能刷新同级别纪录
   - OpenAI发布GPT-Live-1.2模型，支持边接收视频画面边生成提示回应
   - Meta推出Muse Glimmer 1.5模型，面向消费级桌面设备本地化运行
2. 12月19日曾报道OpenAI gpt-oss系列开放模型，现无新增实质性更新；阿里云Qwen4-Max、Mistral Timestral时序大模型等近期已报道产品当日无新动态。
### arXiv 论文
1. [arXiv:2612.36244](https://arxiv.org/abs/2612.36244)《Post-Training Loops Do Work in Hybrid LLMs》：实证混合架构大模型中后训练循环可稳定提升推理性能，代码生成、数学推理任务精度分别提升8.2%、6.7%，为混合大模型训练流程优化提供关键依据。
2. [arXiv:2612.30244v1](https://arxiv.org/abs/2612.30244v1)《DAMG: Difficulty-Aware Model Growth for Efficient Large Language Model Pre-Training》：提出难度感知的模型增长方法，可将大模型预训练效率提升37%，同时保持下游任务性能不下降。
3. [arXiv:2612.10086v1](https://arxiv.org/abs/2612.10086v1)《Sample-Efficient Self-Training and Self-Play for Large Language Models》：提出样本高效的自训练与自博弈框架，可减少大模型微调对标注数据的依赖，同等数据量下推理性能提升12%。
## AI 应用
### 厂商动态
1. 12月23日曾报道12月以来8款AI视频模型密集更新，当日无新增落地动态；OpenAI GPT-6.3 Astra企业场景覆盖、Anthropic Claude 5.6系列商用进展等近期内容无新信息披露。
### arXiv 论文
暂未捕获到该方向当日新增动态。
## 多模态
### 厂商动态
1. [科技日报](http://www.stdaily.com/web/gdxw/2026-12/24/content_635713.html)报道，面壁智能在12月23日技术开放日上发布新一代原生全双工全模态智能体，可实时捕捉动态画面、识别内容并调用工具执行任务，现场演示了AI实时玩切水果游戏，验证了实时感知、思考、行动的端到端能力。
2. 12月19日曾报道三项AI大模型国家标准发布，其中《人工智能 大模型 第5部分：多模态大模型》标准当日无新增落地信息。
### arXiv 论文
1. [arXiv:2612.02712v1](https://arxiv.org/abs/2612.02712v1)《Language as a First-Class Citizen in Multimodal Representation Learning》：提出以语言为核心的多模态表征学习框架，跨模态检索任务精度提升15%，为多模态模型架构设计提供新路径。
2. [arXiv:2612.13190](https://arxiv.org/abs/2612.13190)《Unlocking Global Latent Workspaces at Scale for Naturalistic Multimodal Datasets》：提出面向自然多模态数据集的全局潜在工作空间解锁方法，可支撑大规模多模态数据的高效训练与推理。
## Omni 全模态
暂未捕获到该方向当日新增实质性动态。
## 具身智能
### 厂商动态
1. [环球网](https://m.huanqiu.com/article/4UZfjWVR3LL)12月24日报道，云深处科技正式发布具身导航系统DeepNav，打破机器人对预先建图的依赖，实现无图自主导航、动态目标智能交互、复杂地形自主适应三重突破，为开放场景下机器人规模化落地提供通用能力支撑。
2. 12月21日曾报道广东具身智能大赛珠海站发布35项场景清单，当日无新增项目落地动态；紫东太初ZDTaichu5.1-4B具身基座模型无新增性能披露。
### arXiv 论文
1. [arXiv:2612.22962](https://arxiv.org/abs/2612.22962)《SuperSafe: Safe Humanoid Whole-Body Control via Constrained Reinforcement Learning》：提出基于约束强化学习的人形机器人全身安全控制框架，碰撞风险降低42%，同时保持任务执行效率仅下降3%，解决人形机器人人机协作场景的安全问题。
2. [arXiv:2612.25122v1](https://arxiv.org/abs/2612.25122v1)《RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents》：发布首个具身智能体递归自改进评测基准RoboRSIBench，覆盖12类真实具身任务场景，可量化评估具身智能体的自主迭代能力。
## 本周趋势观察
本周AI领域呈现三个明确演进方向：一是大模型分层定位清晰，云端旗舰模型聚焦复杂专业任务、端侧模型面向消费级设备本地化运行，同时实时交互模型成为厂商布局重点；二是多模态交互从单模态串行处理向原生全双工并行交互演进，支持边感知边决策的模型将成为下一代交互入口的核心载体；三是具身智能产业从技术验证阶段加速向场景落地过渡，政策端标准与场景清单同步释放，技术端导航、安全控制等共性关键能力持续突破，行业整体进入规模化落地前期的关键攻坚期。
