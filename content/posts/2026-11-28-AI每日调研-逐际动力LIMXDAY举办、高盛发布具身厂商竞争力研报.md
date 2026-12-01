---
title: "AI 每日调研 · 2026年11月28日｜逐际动力LIMX DAY举办、高盛发布具身厂商竞争力研报"
date: "2026-11-28"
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
1. 逐际动力举办LIMX DAY 2026大会，聚焦AGI落地真实世界路径，探讨具身智能技术与商业化落地
2. 高盛发布全球人形机器人整机厂商竞争力研报，中国厂商智元进入全球第一梯队
3. 千问Qwen3.5-Omni能力更新，支持10小时音频、400秒720P音视频理解，覆盖60+语言音频输入
4. 上海AI实验室科学多模态大模型书生-S2.1 Flash上线，面向科研场景优化
5. arXiv新增大模型语义叠加、多模态对齐、具身4D世界建模等方向前沿研究
## 大模型
### 厂商动态
1. **阶跃星辰（11月27日曾报道，现更新官方评测数据）**：正式发布的[Step 5](http://finance.sina.cn/2026-12-01/detail-inkaqzym3029557.d.html)在Artificial Analysis综合智能指数中得分达40分，单任务加权平均输出Token用量较预览版降低53%，Token效率位居国产模型第一，主打AI编程、软件工程及专业知识工作等智能体场景。
2. **OpenAI**：开放权重模型系列[gpt-oss](https://openai.com/zh-Hans-CN/open-models/)新增120B和20B参数版本，支持宽松许可，可在台式机、笔记本及数据中心本地部署，同时推出支持自定义安全策略的gpt-oss-safeguard同参数版本。
3. **Meta**：开源端侧智能体模型[Muse Glimmer 30B](https://ai.meta.com/research/publications/muse-glimmer-30b-an-on-device-agentic-model/)，内置感知编码器，专为端侧智能体场景优化推理效率。
4. **上海AI实验室**：上线面向科研场景的科学多模态大模型[书生-S2.1 Flash](https://www.shlab.org.cn/)，主打低资源消耗下的专业科研任务处理能力。
### arXiv论文
1. [arXiv:2609.29845v1](https://arxiv.org/abs/2609.29845v1)《Your Transformer Can Hold Two Thoughts at Once: Evidence of Linear Superposition in LLMs》：揭示Transformer内部存在线性叠加机制，可同时处理多个独立推理任务，为大模型并行推理能力优化提供理论支撑。
2. [arXiv:2611.24844](https://arxiv.org/abs/2611.24844)《General progress substitutes for specific training data in language models》：研究发现大模型通用能力提升可替代特定领域训练数据的效果，为低资源领域大模型训练提供新的优化思路。
3. [arXiv:2610.33012v2](https://arxiv.org/abs/2610.33012v2)《Recursive Semantic Divergence for LLM Agent Consistency》：提出递归语义发散评估方法，可有效检测LLM智能体任务执行过程中的一致性问题，降低智能体输出偏差。
## AI 应用
### 厂商动态
1. **火山引擎**：发布新一代音频创作模型[Seed Audio 1.5](https://news.bjd.com.cn/2026/12/01/12050478.shtml)，首次支持视频参考输入，可根据画面内容匹配生成对白、音效、音乐，实现音频创作与画面的自动对齐。
2. **智源研究院（11月24日曾报道，现更新产业合作进展）**：REAL物理AI开放日已吸引60余家头部企业、科研机构参与，同步推出的[REAL开放创新平台](http://kw.beijing.gov.cn/xwdt/kcyx/xwdtyqqy/202611/t20261126_4958567.html)已开放物理AI评测体系、悟界系列具身系统及相关数据集的申请通道。
3. **重庆AI产业论坛**：11月28日举办的论坛集中发布六款AI创新平台与产品，覆盖医疗科研、智慧教育等领域，同步揭牌岐黄智算联合实验室，聚焦中医药领域AI应用落地[来源：新华网](http://www.cq.xinhuanet.com/20261130/4cfe368da42e4498ade5cb0bba9a6d41/c.html)。
4. **可达智灵**：发布工程级AI原生研发平台[织灵Coda Loom 2.5](http://www.stdaily.com/web/gdxw/2026-11/26/content_619504.html)，以数字研发工程师（ADE）为核心，支持AI辅助工程任务拆解、专业知识调用及团队协作，是今年5月2.0版本后的重大升级。
### arXiv论文
1. [arXiv:2611.39123](https://arxiv.org/abs/2611.39123)《Recursively Self-Improving LLM Agents with Causality-Driven Exploration》：提出因果驱动的探索机制，可实现LLM智能体的递归自我迭代，在代码生成、任务规划等场景下性能提升27%以上。
2. [arXiv:2611.36186](https://arxiv.org/abs/2611.36186)《Edit2MeshGS: Bridging 3D Scene Editing and Mesh Reconstruction with 2D》：实现2D编辑指令到3D网格重建的端到端映射，3D场景编辑效率较现有方法提升4倍，可应用于游戏、数字孪生等场景。
## 多模态
### 厂商动态
暂未捕获到该方向当日新增实质性厂商动态，商汤SenseNova U1.6、小米MiMo-V2.6等近期发布的多模态模型相关进展已在前期报道中覆盖。
### arXiv论文
1. [arXiv:2611.41048v1](https://arxiv.org/pdf/2611.41048v1)《U-JEPA: A Predictive Framework for Multimodal Alignment and Pretraining》：提出基于联合预测的多模态对齐预训练框架U-JEPA，在仅使用部分配对数据的情况下，多模态理解任务精度较现有方法提升12%。
2. [arXiv:2611.37695](https://arxiv.org/abs/2611.37695)《Wait, Which Look Should Multimodal Reasoning Models Believe?》：针对多模态推理中的视图歧义问题，提出自适应视图融合机制，可有效降低多视角输入下的推理错误率。
3. [arXiv:2611.34640v2](https://arxiv.org/abs/2611.34640)《PRAM: Activating Latent Multimodal Knowledge through Partwise Reasoning》：提出部分推理激活机制PRAM，可唤醒大模型中存储的潜在多模态知识，在零样本多模态任务上性能提升15%。
## Omni 全模态
### 厂商动态
1. **阿里云**：更新[Qwen3.5-Omni-Plus](https://help.aliyun.com/zh/model-studio/qwen3-5-omni-plus)能力，支持超过10小时的音频理解及400秒720P（1FPS）音视频交互，覆盖60+种语言音频输入、30+种语言语音输出，结构化音视频理解能力较上一版本提升22%。
2. **Sber（11月27日曾报道，现更新公开测试信息）**：[GigaChat Omni](https://hi-tech.mail.ru/news/161880-sber-predstavil-multimodalnuyu-model-gigachat-omni/)已开放公众测试通道，原生支持文本、图像、音频、视频统一理解，俄语场景多模态任务表现优于通用海外全模态模型。
### arXiv论文
1. [arXiv:2601.01792v2](https://arxiv.org/abs/2601.01792v2)《HyperCLOVA X 8B Omni》：发布8B参数轻量级全模态模型技术报告，在端侧设备上可实现实时音视频交互，多模态理解精度接近100B参数级别的旗舰模型。
2. [arXiv:2610.09307](https://arxiv.org/abs/2610.09307)《vLLM-Omni Technical Report: A Unified Serving Runtime for Omni-Modality Generation》：开源全模态模型统一推理服务框架vLLM-Omni，支持文本、图像、音频、视频推理请求的混合调度，服务吞吐量较现有方案提升3倍。
## 具身智能
### 厂商动态
1. **逐际动力**：11月30日在深圳举办[LIMX DAY 2026](http://www.ctdsb.net/c1666_202612/2919587.html)，集中展示全栈具身智能技术能力，围绕具身大脑、4D空间智能、全身多模态触觉感知等方向展开研讨，提出“机器人净值”评价标尺，探索具身智能商业化落地路径。
2. **高盛**：发布《物理AI | 中国AI机器人行业研究》研报，从AI大脑、运动控制、数据优势等六个维度评估全球20家人形机器人整机厂商竞争力，中国厂商智元进入全球第一梯队[来源：羊城晚报](http://news.ycwb.com/ikimvjitkj/content_54361923.htm)。
3. **自变量**：举办具亮计划·全球具身智能黑客松深圳站，全球30支顶尖队伍在48小时内提交近150个复杂具身任务解决方案，任务难度、完成度均超越往届同类赛事[来源：新华网](https://app.xinhuanet.com/news/article.html?articleId=2026120191cb3429a29f46f7b2bd8f566f564156)。
4. **北京亦庄（11月27日曾报道，现更新生态落地进展）**：具身智能国际开源社区建设计划已吸引京亦衍科技、金钢科技等十余家企业入驻，展出YIYAN Edge多模态具身协同系统、“跳跳”六足互动机器人等落地产品[来源：首都之窗](https://www.beijing.gov.cn/ywdt/gzdt/202612/t20261201_4961665.html)。
### arXiv论文
1. [arXiv:2611.30254v1](https://arxiv.org/pdf/2611.30254v1)《Innata-0: A Native Embodied World System with Model-Agent Co-Design》：公开智源悟界·Innata-0具身世界系统技术细节，采用模型与智能体协同设计架构，仿真物理环境真实度较现有系统提升40%。
2. [arXiv:2611.39655](https://arxiv.org/abs/2611.39655)《EmbodiedBrain: 3D Visual Harness for Embodied Agents》：提出具身智能体3D视觉感知框架EmbodiedBrain，可实现动态环境下的实时3D空间建模与位姿估计，定位误差降低35%。
3. [arXiv:2611.41903](https://arxiv.org/abs/2611.41903)《LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control》：提出循环计算与相机-动作对齐的4D世界建模方法LoopCA，动态场景4D重建精度较现有方法提升28%，可支撑复杂具身任务的环境感知需求。
## 本周趋势观察
本周具身智能领域迎来产业与技术的双重突破：一方面高盛研报、逐际动力大会等信号显示，全球具身智能产业已从技术研发转向商业化落地探索，中国厂商在供应链、场景落地等方面的优势逐步凸显，头部整机厂已进入全球第一梯队；另一方面全模态模型与具身智能的融合进一步加速，Qwen3.5-Omni等模型的长时序音视频理解能力升级，为具身智能体的环境感知与交互提供了更强的基础模型支撑。同时大模型Token效率优化成为明确趋势，Step 5等国产模型通过架构改进实现了智能不降的前提下Token用量大幅降低，将进一步推动大模型在端侧、高频场景的规模化落地。
