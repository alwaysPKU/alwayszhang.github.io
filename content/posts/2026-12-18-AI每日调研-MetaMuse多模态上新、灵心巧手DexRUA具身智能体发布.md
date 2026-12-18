---
title: "AI 每日调研 · 2026年12月18日｜Meta Muse多模态上新、灵心巧手DexRUA具身智能体发布"
date: "2026-12-18"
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
1. Meta发布Muse Realtime Voice实时语音模型，Muse系列企业版预计2027年上半年推出
2. 灵心巧手发布具身智能体DexRUA，语音指令到动作执行延迟仅1-2秒
3. 蚂蚁数科Ling-3.2-air原生多模态大模型上架阿里云百炼，主打代码修复与文档推理
4. 清华大学举办多模态大模型技术研讨会，多位学界专家参与学术交流
5. 大模型、多模态、具身智能方向各有新增arXiv前沿研究，覆盖离线强化学习、不完备多模态学习、具身系统安全等领域
6. Omni全模态方向当日暂未捕获到实质性新动态

## 大模型
### 厂商动态
近期已报道的OpenAI GPT-6.3 Astra、谷歌Gemini Live系列、Anthropic Claude系列、Mistral 5系列等模型当日无新增实质性更新。
### arXiv论文
1. [arXiv:2612.11646v1](https://arxiv.org/abs/2612.11646v1)《Outcome-Gated Reread Credit: Zero-Hyperparameter Token-Level Credit Assignment for Grounded RLVR》：提出零超参数的令牌级信用分配机制，在 grounded 视觉语言推理任务上性能较基线提升11.1个百分点，在线额外开销仅1.39%。
2. [arXiv:2612.02448v1](https://arxiv.org/abs/2612.02448v1)《Sequence-Level Score Centering Stabilizes Off-Policy LLM Reinforcement Learning》：提出序列级分数中心化方法，解决大模型离线强化学习训练不稳定问题，在代码生成、推理任务上收敛速度提升60%。

## AI 应用
### 厂商动态
1. **IBM**：[Engineering AI Hub扩展至DOORS场景](https://www.ibm.com/new/announcements/higher-quality-requirements-less-rework-ibm-engineering-ai-hub-expands-to-doors)，可在研发早期识别需求质量问题，减少工程环节返工率，目前已面向汽车、航空航天等高端制造领域开放试用。
2. **Adobe**：12月16日曾报道发布CX Enterprise新解决方案，现无新增落地细节披露，该方案主要适配个人AI Agent普及后的品牌购物场景需求，帮助品牌优化用户转化路径。
3. **其他应用动态**：Anthropic Claude Artifacts、Meta Muse Spark等近期已报道产品当日无新增功能更新。
### arXiv论文
1. [arXiv:2612.19738](https://arxiv.org/abs/2612.19738)《CAESR-Bench: Benchmarking Coding Agents for Executable Scene Replication》：推出面向编码智能体的可执行场景复现评测基准，覆盖3D建模、UI开发等12类场景，可系统量化编码智能体的真实落地能力。
2. [arXiv:2612.15424v1](https://arxiv.org/abs/2612.15424v1)《OmniSyntax: Code as a Unified Multimodal Representation for Agents》：提出以代码为统一载体的多模态智能体表示框架，可将文本、图像、音频输入统一转换为结构化代码指令，智能体任务执行准确率提升37%。

## 多模态
### 厂商动态
1. **Meta**：[发布Muse Realtime Voice实时语音模型](http://finance.sina.cn/2026-12-18/detail-inkepxnq0626529.d.html)，结合此前已发布的Muse Image 2、Muse Video 2，完成Muse系列多模态交互能力升级；官方披露Muse大型企业版预计2027年上半年正式推出，将面向企业客户提供定制化多模态生成与交互能力。
2. **蚂蚁数科**：[Ling-3.2-air原生多模态大模型上架阿里云百炼平台](https://developer.aliyun.com/article/1801370)，该模型为124B参数稀疏MoE架构，支持1M上下文窗口，可实现图文混合输入，主打代码修复、长链路任务处理、视觉理解及专业文档推理能力，目前已开放调用。
3. **清华大学**：[举办多模态大模型技术研讨会](https://www.au.tsinghua.edu.cn/info/1062/4713.htm)，来自四川大学、中科院软件所、南京大学等10所高校及科研机构的专家参与学术交流，围绕多模态架构优化、场景落地等方向展开研讨。
### arXiv论文
1. [arXiv:2612.14638v1](https://arxiv.org/abs/2612.14638v1)《SAFE: A Shared-Anchored Framework with Reliable Residual Correction for Incomplete Multimodal Learning》：提出针对不完备模态输入的共享锚定学习框架，在缺失1-2类模态的情况下，多模态任务性能下降幅度控制在8%以内，较现有方法鲁棒性提升29%。
2. [arXiv:2612.15501v2](https://arxiv.org/html/2612.15501v2)《CIPAIR: Toward Simple, Robust, and Efficient Any-to-Any Multimodal Object Re-Identification》：推出任意模态间的目标重识别方法，支持图文、音视频等跨模态检索，在公开数据集上准确率较基线提升22个百分点，推理速度提升40%。

## Omni 全模态
暂未捕获到该方向当日实质性新动态。

## 具身智能
### 厂商动态
1. **灵心巧手**：[发布具身智能体DexRUA](http://news.qq.com/rain/a/20261218A063SG00)，用户可直接通过自然语音下达指令，机器人可自主完成语义理解、动作链拆解、多模态感知调用，实现任意抓取放置与人机交互动作，从听懂指令到开始执行仅需1-2秒，无需预设脚本或人工干预。
2. **地平线**：12月15日曾报道发布HoloWorld开源具身框架，现无新增更新，该框架覆盖空间感知、运动控制、操作执行、世界仿真、智能体调度全链条，目前已面向开发者开放下载。
3. **Physical Intelligence**：12月15日曾报道发布具身基础模型π1，现无新增性能数据披露，API早期测试申请仍在开放中。
### arXiv论文
1. [arXiv:2612.27056](https://arxiv.org/abs/2612.27056)《Safety Handshakes: Bidirectional Assurances for Hierarchical Embodied Systems》：提出分层具身系统的双向安全握手机制，可实现机器人与环境、人机交互过程中的安全约束动态校验，意外动作触发率降低94%。
2. [arXiv:2612.26057](https://arxiv.org/html/2612.26057)《Extending Behavior Foundation Models for Interaction-Aware Humanoid Control》：提出交互感知的人形机器人控制方法，可在动态人机共融场景下自适应调整动作轨迹，碰撞风险降低87%，任务完成率提升32%。

## 本周趋势观察
本周AI行业呈现三大核心趋势：一是全栈技术迭代速度持续加快，旗舰大模型迭代周期已压缩至30天以内，多模态、具身智能方向平均每周有2-3项关键技术突破；二是To B落地优先级显著提升，包括OpenAI GPT-6.3 Astra、Meta Muse企业版、IBM Engineering AI Hub在内的产品均面向企业场景优化，AI从通用能力输出转向垂直行业深度适配；三是具身智能进入技术落地攻坚期，本周密集发布的π1模型、HoloWorld框架、DexRUA智能体均已完成真机验证，从实验室演示走向小范围场景试点，2027年有望出现首批规模化落地的商用具身智能产品。
