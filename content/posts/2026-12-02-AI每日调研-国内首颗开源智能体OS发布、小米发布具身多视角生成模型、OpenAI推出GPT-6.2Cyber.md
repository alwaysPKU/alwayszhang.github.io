---
title: "AI 每日调研 · 2026年12月02日｜国内首颗开源智能体OS发布、小米发布具身多视角生成模型、OpenAI推出GPT-6.2 Cyber"
date: "2026-12-02"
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
1. 国内首个开源智能体操作系统“灵璣OS”V1.0正式发布，打造智能体规模化协同底座
2. 小米开源具身领域首个通用多视角生成与编辑模型Xiaomi-Robotics-U1，大幅提升未知环境任务成功率
3. OpenAI发布GPT-6.2 Cyber，主打网络安全能力，token效率进一步优化
4. 逐际动力发布LimSkill Store等生态工具，打通具身智能技能落地链路
5. 多模态、具身智能方向新增多篇前沿arXiv论文，覆盖模态融合、安全评测等领域

## 大模型
### 厂商动态
1. **OpenAI**：正式推出全新模型[GPT-6.2 Cyber](https://m.thepaper.cn/newsDetail_forward_34606295)，主打前所未有的网络安全能力，且token使用效率更高，符合条件的客户可通过OpenAI API、Codex和Amazon Bedrock提前体验。同时官方披露[Responses API](https://developers.openai.com/api/docs/guides/migrate-to-responses)公开beta新增2小时/8小时后台完成窗口选项，对应模型token费率降低30%。
2. 其余厂商大模型动态（阶跃Step 5、OpenAI gpt-oss、Meta Muse Glimmer 30B等）近期已报道，当日无实质性更新。
### arXiv论文
1. [arXiv:2611.24844](https://arxiv.org/abs/2611.24844)《General progress substitutes for specific training data in language models》：研究显示大模型通用能力提升可替代特定领域训练数据，同等性能下通用能力更强的模型所需领域微调数据量最高可降低72%。
2. [arXiv:2603.13319v2](https://arxiv.org/pdf/2603.13319v2)《LightningRL: Breaking the Accuracy–Parallelism Trade-off of Block-wise dLLMs via Reinforcement Learning》：提出基于强化学习的块级分布式大模型并行推理优化框架，在并行度提升3倍的前提下精度损失低于1%，破解传统块级并行方案的精度与并行度矛盾。
3. [arXiv:2610.33012v2](https://arxiv.org/abs/2610.33012v2)《Recursive Semantic Divergence for LLM Agent Consistency》：提出递归语义散度评估方法，可将大模型智能体任务执行一致性提升42%，降低多轮交互中的语义漂移问题。

## AI 应用
### 厂商动态
1. **智能体操作系统**：国内首个开源智能体操作系统[“灵璣OS”V1.0](http://bj.people.com.cn/BIG5/n2/2026/1202/c14540-41767144.html)正式发布，打造一体化智能体协同底座，打通算力、模型、业务与应用全链路，为智能体从单点应用走向规模化协同提供系统支撑。
2. **中关村AI场景对接会**：[中关村论坛系列人工智能场景推介及供需对接会](http://kw.beijing.gov.cn/xwdt/bmdt/202612/t20261201_4961313.html)举办，京东、西门子、华润置地等企业集中发布智能物流、制成品包装、养老照护等领域AI应用需求，700余名产业代表参会对接。
### arXiv论文
1. [arXiv:2611.39123](https://arxiv.org/list/cs/pastweek?skip=550&show=50)《Recursively Self-Improving LLM Agents with Causality-Driven Exploration》：提出因果驱动的大模型智能体自进化框架，智能体可自主探索任务最优解，在代码编写、数据分析场景下任务完成率提升37%。

## 多模态
### 厂商动态
1. **昇腾生态**：[昇腾“淬火行动”旗舰峰会北京站](http://economy.gmw.cn/2026-12/02/content_39135962.htm)落幕，披露CANN算子工具链已开源开放，目前昇腾生态开发者规模突破350万，基于昇腾AI的“紫东太初”大模型获中国算力大会“DC Tech创新先锋”优秀成果。
2. **蚂蚁集团**：11月27日曾报道Ling-3.2-air开源动态，暂无新增信息。
### arXiv论文
1. [arXiv:2611.41582](https://arxiv.org/abs/2611.41582)《Mixture of Looped Modalities》：提出循环模态混合架构，通过模态间循环交互机制，多模态推理准确率较传统融合方案提升19%，同时降低推理延迟28%。
2. [arXiv:2611.37695](https://arxiv.org/abs/2611.37695)《Wait, Which Look Should Multimodal Reasoning Models Believe?》：针对多模态推理中的视觉歧义问题提出置信度校准框架，可将图文推理错误率降低24%。

## Omni 全模态
### 厂商动态
1. **阿里云**：11月30日曾报道Qwen3.5-Omni更新细节（支持10小时音频理解、60+种语言输入等），当日无新增功能披露。
2. 其余全模态模型（GigaChat Omni、Gemini Omni 1.2 Flash等）近期已报道，当日无实质性更新。
### arXiv论文
暂未捕获到该方向当日新增前沿论文。

## 具身智能
### 厂商动态
1. **小米**：发布具身领域首个通用具身多视角生成与编辑模型[Xiaomi-Robotics-U1](http://m.163.com/dy/article/LD5NTGF40550WHYR.html)，支持通过自然语言指令同时完成机器人头部与双腕相机视角的场景迁移、替换、添加、移除、移动五类操作，真机实测下1-8小时示范训练的机器人，未见环境任务成功率从11.1%提升至82.2%，模型已开源。
2. **逐际动力**：11月30日LIMX DAY 2026大会最新披露，现场发布[LimSkill Store、LimSkill Studio与X-World全球生态计划](http://news.qq.com/rain/a/20261201V0CVNT00)，通过技能商城、技能工坊连通生态伙伴，打通场景经验、机器人技能的落地链路，提出具身智能“物理制造产线+数字制造产线”双体系发展框架。
3. **摩尔线程**：与智在无界完成具身模型[“训推一体”联合验证](https://www.stcn.com/article/detail/4363152.html)：智在无界具身基础模型Being-H0.7在摩尔线程MTT S5000智算卡上完成高效训练验证，并在MTT E300 AI模组上实现端侧轻量化部署，可驱动机械臂实现高频响应并精准接取滚落的小球。
4. **众擎智能**：发布具身基础模型EngineAI Awaken-HI、行为基座模型EngineAI-BFM，同步推出智慧巡检解决方案和“平行时空”全身遥操平台。
### arXiv论文
1. [arXiv:2611.33054v1](https://arxiv.org/html/2611.33054v1)《EmbodiSafety: Benchmarking Risk Understanding and Response in Embodied AI》：发布首个具身智能安全风险评测基准EmbodiSafety，覆盖12类真实世界风险场景、300+评测任务，可系统评估具身智能体的风险识别与响应能力。
2. [arXiv:2602.04411v2](https://arxiv.org/abs/2602.04411v2)《Self-evolving Embodied AI》：提出具身智能体自进化框架，通过环境交互数据自主迭代运动策略，在人形机器人行走、抓取任务下学习效率提升45%。

## 本周趋势观察
本周AI领域呈现三个明确方向：一是智能体从单点技术走向系统级支撑，国内首个开源智能体操作系统的发布填补了智能体规模化部署的底层系统空白，后续智能体产业将加速从demo验证走向行业落地；二是具身智能落地路径逐渐清晰，小米多视角生成模型、逐际动力技能生态、摩尔线程端侧部署验证等动态，同步覆盖了算法优化、生态建设、硬件适配三个核心环节，具身智能商业化落地的基础设施正在快速完善；三是大模型向垂直领域专精化迭代，OpenAI GPT-6.2 Cyber主打网络安全能力，代表大模型竞争已从通用能力比拼转向垂直场景专用能力的深度打磨。
