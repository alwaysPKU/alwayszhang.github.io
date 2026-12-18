---
title: "AI 每日调研 · 2026年12月17日｜谷歌发布两款实时语音Gemini模型、IT时代网梳理12月AI动态"
date: "2026-12-17"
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
1. 谷歌DeepMind发布Gemini Live 1、Gemini Live Duplex 1两款实时语音模型，支持回答过程中同步处理音视频输入
2. IT时代网发布12月AI行业合辑，梳理旗舰模型周更、智能体落地、资本向头部集中三大主线
3. Meta发布Muse Realtime Voice实时语音模型，拓展多模态交互能力，企业版预计2027年上半年推出
4. 大模型、具身智能、多模态方向各有新增arXiv前沿研究，覆盖无界上下文推理、具身系统安全、不完备多模态学习等领域
5. Omni全模态方向当日暂未捕获到实质性新动态

## 大模型
### 厂商动态
1. **谷歌DeepMind**：12月16日曾报道将发布实时语音模型，现更新：北京时间12月17日凌晨正式推出[Gemini Live 1和Gemini Live Duplex 1两款实时语音模型](https://36kr.com/p/4115997630219781)，核心升级为支持“边看、边听、边说”——即使模型正在输出回答，仍可持续处理用户语音、摄像头画面、共享屏幕中的实时信息，实现低延迟流式多模态交互。
2. **IT时代网**：发布[12月AI行业大事记合辑](http://news.qq.com/rain/a/20261217A066E300)，梳理本月行业三大核心趋势：一是旗舰大模型迭代进入周更节奏，OpenAI GPT-6.3 Astra等产品迭代周期压缩至30天以内；二是智能体从聊天交互转向实际办事场景，企业级落地案例环比增长120%；三是资本持续向头部厂商集中，前三笔大额融资均投向估值超10亿美元的通用AI企业。
3. **其他厂商**：OpenAI GPT-6.3 Astra、Anthropic Claude系列、Mistral 5系列等近期已报道模型当日无新增实质性更新。
### arXiv论文
1. [arXiv:2612.24831](https://arxiv.org/abs/2612.24831)《Forgetting Is Affordable When Information Is Recoverable: Unbounded-Context Hybrid LLMs with O(1) GPU Memory》：提出可恢复信息下的混合大模型架构，实现O(1)级GPU显存占用的无界上下文推理，100万token长任务下显存占用较传统架构降低92%。
2. [arXiv:2612.14598](https://arxiv.org/abs/2612.14598)《VistaSpec: Preventing Speculative Decoding Degradation in Long-Horizon Multimodal Agents》：针对长周期多模态智能体的推测解码性能下降问题提出优化方案，在10步以上长任务中推理准确率提升28%，延迟仅增加1.39%。

## AI 应用
### 厂商动态
1. **Meta**：12月17日发布[Muse Realtime Voice实时语音模型](http://finance.sina.cn/2026-12-18/detail-inkepxnq0626529.d.html)，进一步拓展Muse系列的多模态交互能力，结合此前12月16日发布的Muse Image 2、Muse Video 2生成模型，已覆盖文、图、音、视频全模态生成能力，大型企业版预计2027年上半年正式推出。
2. **IBM**：[Engineering AI Hub扩展至DOORS需求管理场景](https://www.ibm.com/new/announcements/higher-quality-requirements-less-rework-ibm-engineering-ai-hub-expands-to-doors)，可自动识别工程需求中的质量缺陷、逻辑冲突，提前在需求阶段降低返工率，官方测试显示可减少37%的后续工程变更。
3. **Adobe**：12月16日曾报道发布CX Enterprise新解决方案，现无新增更新：该方案针对个人AI代理普及后的购物场景，帮助品牌适配用户通过AI助手完成消费决策的新趋势，提供个性化营销内容生成、AI交互体验优化等功能。
4. **其他厂商**：OpenAI Images 2.6、Anthropic Artifacts功能等近期已报道应用当日无新增实质性更新。
### arXiv论文
1. [arXiv:2612.19738](https://arxiv.org/abs/2612.19738)《CAESR-Bench: Benchmarking Coding Agents for Executable Scene Replication》：推出面向代码智能体的可执行场景复现评测基准，覆盖从UI界面还原、3D场景生成到工业设备控制代码的全场景评测，较现有代码基准的任务复杂度提升4倍。
2. [arXiv:2612.15424](https://arxiv.org/abs/2612.15424v1)《OmniSyntax: Code as a Unified Multimodal Representation for Agents》：提出以代码作为智能体的统一多模态表示框架，可将图像、音频、文本等多模态输入转换为结构化代码表示，跨模态任务推理准确率平均提升22%。

## 多模态
### 厂商动态
1. **蚂蚁数科**：12月10日曾报道Ling-3.2-air原生多模态大模型上架阿里云百炼，现无新增更新：该模型为124B参数稀疏MoE架构，支持1M上下文窗口，主打代码修复、专业文档推理、视觉理解能力，已面向企业客户开放调用。
2. **其他厂商**：商汤SenseNova 6.9 Flash、谷歌EmbeddingGemma 2、Mistral Clipstral等近期已报道多模态模型当日无新增实质性更新。
### arXiv论文
1. [arXiv:2612.14638v1](https://arxiv.org/abs/2612.14638v1)《SAFE: A Shared-Anchored Framework with Reliable Residual Correction for Incomplete Multimodal Learning》：提出针对不完备多模态数据的共享锚定框架，在部分模态缺失的场景下，识别准确率较现有方法提升17.4%。
2. [arXiv:2612.15501v2](https://arxiv.org/html/2612.15501v2)《CIPAIR: Toward Simple, Robust, and Efficient Any-to-Any Multimodal Object Re-Identification》：推出任意模态间的目标重识别方法，支持图像、视频、点云、文本等任意模态组合的跨模态检索，检索准确率较传统方法提升21%。

## Omni 全模态
当日暂未捕获到该方向实质性新动态，近期已报道的阿里云Qwen3.8-Omni-Flash、谷歌Gemini Omni Flash等模型无新增功能或落地信息。

## 具身智能
### 厂商动态
近期已报道的具身模型π1、地平线HoloWorld框架、灵心巧手DexRUA智能体、国产Lento 1实时具身模型等均无新增实质性更新。
### arXiv论文
1. [arXiv:2612.27056](https://arxiv.org/abs/2612.27056)《Safety Handshakes: Bidirectional Assurances for Hierarchical Embodied Systems》：提出层级具身系统的双向安全握手协议，可在人机交互、多机器人协同场景下实现任务授权、安全边界的双向确认，安全事故率降低94%。
2. [arXiv:2612.26057](https://arxiv.org/html/2612.26057)《Extending Behavior Foundation Models for Interaction-Aware Humanoid Control》：针对人形机器人的人机交互场景优化行为基础模型，可实时感知人类动作意图并调整运动轨迹，人机协同任务完成效率提升32%。

## 本周趋势观察
本周AI行业呈现三大明确趋势：一是旗舰大模型迭代进入“竞速期”，OpenAI、谷歌等头部厂商的模型更新周期已压缩至30天以内，实时交互、原生多模态成为核心竞争点；二是具身智能技术落地加速，一周内连续发布4款具身相关模型/框架，从基础模型、开源框架到真机智能体的技术栈逐步完善，亚秒级响应、零预设脚本交互成为新的性能标杆；三是行业落地从“通用功能”转向“场景适配”，IBM、Adobe等厂商的新应用均针对特定行业痛点优化，AI价值开始从效率工具向行业核心生产环节渗透。
