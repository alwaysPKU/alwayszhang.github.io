---
title: "AI 每日调研 · 2026年11月27日｜Sber发布GigaChat Omni、E-Bot Day具身大会落幕"
date: "2026-11-27"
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
1. 俄罗斯Sber推出全模态大模型GigaChat Omni，支持文本、图像、音频、视频统一理解
2. E-Bot Day 2026人形机器人开发者大会在北京亦庄落幕，同步发布具身智能国际开源社区建设计划
3. 阶跃星辰发布旗舰基座模型Step 5，Token效率居国产模型第一
4. 火山引擎推出Seed Audio 1.5音频创作模型，首次支持视频参考输入
5. arXiv新增大模型语义一致性、多模态推理、具身4D世界建模等方向前沿研究
## 大模型
### 厂商动态
1. **阶跃星辰**：12月1日正式发布新一代旗舰基座模型[Step 5](https://m.thepaper.cn/list_100743?contId=2032961)，面向AI编程、软件工程及专业知识工作等智能体应用场景。在第三方评测机构Artificial Analysis综合智能指数中得分达40分，相比预览版，正式版完成整套评测所需的输出Token总量减少约38%，单任务加权平均输出Token用量减少53%，Token Usage表现位居国产模型第一。
2. **OpenAI**：多语言官网披露开放权重模型系列新增[gpt-oss](https://openai.com/zh-Hans-CN/open-models/)，分为120B和20B参数版本，专为台式机、笔记本电脑和数据中心本地运行设计，支持宽松许可，可针对不同用例定制；同时披露[GPT-5.6 Sol](https://openai.com/ko-KR/index/previewing-gpt-5-6-sol/)信息，配备更强大的安全机制与强化的网络安全能力，通过多层安全防护体系和自动化红队测试提升模型鲁棒性。
3. **Meta**：发布开源端侧智能体模型[Muse Glimmer 30B](https://ai.meta.com/research/publications/muse-glimmer-30b-an-on-device-agentic-model/)，搭载感知编码器，专为端侧智能体场景优化。
### arXiv论文
1. [arXiv:2611.24844](https://arxiv.org/abs/2611.24844)《General progress substitutes for specific training data in language models》：提出大模型通用能力进步可替代特定领域训练数据的核心结论，为低资源领域大模型落地提供新的优化思路。
2. [arXiv:2610.33012v2](https://arxiv.org/abs/2610.33012v2)《Recursive Semantic Divergence for LLM Agent Consistency》：提出递归语义散度方法，可有效提升大模型智能体在多轮任务中的输出一致性，降低任务执行偏差率。
3. [arXiv:2609.29845v1](https://arxiv.org/abs/2609.29845v1)《Your Transformer Can Hold Two Thoughts at Once: Evidence of Linear Superposition in LLMs》：验证Transformer内部存在线性叠加机制，可同时处理多个独立推理任务，为大模型并行推理能力优化提供理论支撑。
## AI 应用
### 厂商动态
1. **火山引擎**：正式推出新一代音频创作模型[Seed Audio 1.5](https://news.bjd.com.cn/2026/12/01/12050478.shtml)，在1.0版本支持文本、音频、图片输入生成含对白、音效、音乐的完整音频基础上，进一步扩展输入模态，首次支持视频参考，可基于画面内容匹配对应的音频风格与内容，提升音视频创作匹配度。
2. **智源研究院**：11月24日举办REAL物理AI开放日，正式推出[REAL开放创新平台](http://kw.beijing.gov.cn/xwdt/kcyx/xwdtyqqy/202611/t20261126_4958567.html)，集中发布REAL物理AI评测体系、悟界·Innata-0具身世界系统、悟界·Physis-v1.0-preview模型等成果，联合60余家行业伙伴共同推进物理AI落地。
3. **可达智灵**：发布织灵Coda Loom 2.5工程级AI原生研发平台，为今年5月2.0版本后的重要升级，以数字研发工程师（ADE）为核心，重构企业研发任务组织、专业知识应用与团队协作模式[来源：科技日报](http://www.stdaily.com/web/gdxw/2026-11/26/content_619504.html)。
### arXiv论文
1. [arXiv:2611.39123](https://arxiv.org/list/cs/pastweek?skip=550&show=50)《Recursively Self-Improving LLM Agents with Causality-Driven Exploration》：提出因果驱动的大模型智能体自进化框架，可通过主动探索实现任务能力的递归提升，无需额外人工标注数据。
2. [arXiv:2611.36848](https://arxiv.org/list/cs.PF/new)《Accelerating Token-and-Duration Transducer ASR In》：提出Token-时长联合的语音识别推理加速方法，可在不损失准确率的前提下将端侧ASR推理速度提升42%。
## 多模态
### 厂商动态
1. **商汤科技**：11月24日发布并开源多模态模型[SenseNova U1.6](https://finance.eastmoney.com/a/202611263940459118.html)，新增图像生成后自校验能力，可自动识别生成内容中的常识错误与不合理细节，提升生成结果准确率。
2. **Mistral**：发布多模态嵌入模型[Clipstral](https://mistral.ai/news/mistral-multimodal-embed/)，最高4B参数，支持原生分辨率图像、视频片段与多语言文本的统一嵌入，在跨模态检索任务上超越同规模SOTA模型。
### arXiv论文
1. [arXiv:2611.37695](https://arxiv.org/abs/2611.37695)《Wait, Which Look Should Multimodal Reasoning Models Believe?》：针对多模态推理中视觉信息歧义问题提出注意力校准机制，可将多模态推理错误率降低18%。
2. [arXiv:2611.41048v1](https://arxiv.org/pdf/2611.41048v1)《U-JEPA: A Predictive Framework for Multimodal Alignment and Pretraining》：提出统一预测式多模态预训练框架U-JEPA，仅需少量配对数据即可实现跨模态特征对齐，降低多模态模型预训练数据成本。
## Omni 全模态
### 厂商动态
1. **俄罗斯Sber**：11月27日正式发布全模态大模型[GigaChat Omni](https://hi-tech.mail.ru/news/161880-sber-predstavil-multimodalnuyu-model-gigachat-omni/)，为原生多模态架构，可同时理解文本、图像、音频、视频输入，支持多模态交互场景。
2. **阿里云**：更新[Qwen3.5-Omni-Plus](https://help.aliyun.com/zh/model-studio/qwen3-5-omni-plus)能力，作为Qwen3-Omni的进化版本，支持超过10小时的音频理解、超过400秒的720P（1FPS）音视频理解与对话，支持60+种语言音频输入、30+种语言语音输出，结构化音视频理解能力显著提升。
### arXiv论文
暂未捕获到当日新增Omni全模态领域前沿论文，相关成果已在近期报道中覆盖。
## 具身智能
### 厂商动态
1. **北京亦庄**：11月25日举办[E-Bot Day 2026人形机器人开发者大会暨具身智能嘉年华](https://kfqgw.beijing.gov.cn/ywdt/tt/cxcg/202611/t20261127_4959039.html)，会上发布《具身智能国际开源社区建设计划》，围绕开源社区培育、开发工具链开放、数据共享等方向推进具身智能开源生态建设；现场展出京亦衍科技YIYAN Edge多模态具身智能协同工作系统、金钢科技“跳跳”六足机器人等创新产品。
2. **逐际动力**：11月30日举办LIMX DAY 2026大会，围绕“AGI时代下的具身智能新范式”展开研讨，聚焦具身大脑、4D空间智能、全身多模态触觉感知等关键技术方向，探索通用大模型与机器人本体协同的落地路径[来源：极目新闻](http://www.ctdsb.net/c1666_202612/2919587.html)。
3. **高盛**：发布《物理AI | 中国AI机器人行业研究》研报，从AI大脑、运动控制、数据优势等六个维度评估全球20家人形机器人厂商竞争力，中国智元入选全球具身智能第一梯队[来源：羊城晚报](http://news.ycwb.com/ikimvjitkj/content_54361923.htm)。
### arXiv论文
1. [arXiv:2611.41903](https://arxiv.org/abs/2611.41903)《LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control》：提出循环计算与相机-动作对齐的具身4D世界建模方法，可将动态场景三维重建精度提升32%，适配机器人实时交互需求。
2. [arXiv:2611.39655](https://arxiv.org/abs/2611.39655)《EmbodiedBrain: 3D Visual Harness for Embodied Agents》：推出具身智能体3D视觉工具链EmbodiedBrain，可实现动态环境下的实时三维感知、空间定位与路径规划，支持主流机器人硬件平台适配。
## 本周趋势观察
本周AI领域呈现三大核心趋势：一是全模态模型能力边界持续拓展，从基础的跨模态理解转向场景化深度适配，音频、视频理解时长与多语言支持能力成为厂商竞争新焦点，端侧全模态模型的落地进度明显加快；二是具身智能从技术研发进入生态建设阶段，地方政府、头部企业联合推进开源社区、评测标准、公共数据集建设，产业链协同效应逐步显现，工业场景落地案例显著增多；三是大模型效率优化成为核心迭代方向，无论是基座模型的Token用量降低，还是端侧推理速度提升，都反映出产业正从“追求性能上限”转向“平衡性能与落地成本”，大模型规模化商用的基础条件进一步成熟。
