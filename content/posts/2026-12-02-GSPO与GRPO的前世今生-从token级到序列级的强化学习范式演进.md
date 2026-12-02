---
title: "GSPO 与 GRPO 的前世今生：从 token 级到序列级的强化学习范式演进"
date: 2026-12-02
categories:
  - AI
  - 技术
tags:
  - 强化学习
  - GRPO
  - GSPO
  - RLVR
  - 后训练
  - MoE
  - DeepSeek-R1
  - Qwen3
---

> 这是「HalfSugar」的深度调研系列。GRPO 让 DeepSeek-R1 学会思考，GSPO 让 Qwen3 的 MoE 在长训练中不崩——同属"组内相对优势"家族，一个是 token 级，一个是序列级。本文梳理它们的前世（从 PPO 到 RLVR 的三十年）、今生（GSPO 如何修正 GRPO 的隐患并被 Qwen3 全家采用），以及 2026 年把 GRPO 理论合法化的那批工作。

# GSPO 与 GRPO 的前世今生：从 token 级到序列级的强化学习范式演进

## 一、为什么这两兄弟值得单开一篇

2025 年被 Sebastian Raschka 总结为 **"RLVR + GRPO"之年**——就像 2022 年是 "RLHF + PPO" 之年、2016 年是 "AlphaGo + MCTS" 之年。GRPO（Group Relative Policy Optimization）从 DeepSeekMath 的一篇数学推理论文出发，一年内成为几乎所有开源推理模型的默认训练算法；然后 2025 年 7 月，Qwen 团队贴脸开了个"补丁版"——**GSPO（Group Sequence Policy Optimization）**，声称找到了 GRPO 在长训练中"不可逆崩溃"的根因，并在一个月后交付了用它训练的 Qwen3 三件套。

这两兄弟的关系非常微妙：GSPO **不是推翻 GRPO，而是 GRPO 的一次"粒度纠偏"**——保留组内相对优势估计不变，只把重要性采样与裁剪的粒度从 token 提到序列。理解这个演进，等于同时理解了 RLVR 技术栈为什么长这样、MoE 为什么难训 RL、以及"信用分配该多细"这个争论的谱系。

本文按时间线：**PPO 的痛点 → GRPO 的出生（DeepSeekMath）→ R1 引爆 → 变体大爆炸 → GRPO 的隐患 → GSPO 的修正 → Qwen3 实践 → 2026 理论合法化**。

## 二、前世（一）：PPO 的沉重肉身，RLHF 时代的成本病

一切要从 RLHF 说起。经典 RLHF 的强化学习阶段用的是 PPO（Schulman et al., 2017），其核心结构是 **actor-critic**：除了要训练的策略模型（actor），还要同时训一个价值模型（critic / value model），用来估计每个 token 位置的期望回报，从而提供逐 token 的优势估计（GAE）。

工程上的致命点在于：**价值模型通常和策略模型一样大**。训一个 7B 模型的 PPO，显存里要同时住着 7B 策略 + 7B 价值模型 + 参考模型 + 奖励模型，相当于四个模型的内存吃住。规模到 70B、甚至 MoE 之后，这笔开销直接劝退。更麻烦的是，价值学习本身很难：LLM 的奖励信号往往只在整条回答结束时到达（稀疏、延迟），价值模型对中间步骤的预测值既难训又不可靠（后来 VinePPO 那篇甚至实测 critic 对推理步骤的排序"仅略好于随机"）。

所以 2023 年底到 2024 年初，业界已经在找"能不能不要 critic"的方案。

## 三、前世（二）：GRPO 的出生——DeepSeekMath 的"组内相对"手术

2024 年 2 月，DeepSeek 在《DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models》中正式提出 **GRPO**，动机写得直白：PPO 的价值模型是"巨大的内存与计算负担"，而且效果依赖价值估计的可靠性。

### 核心手术：用"组内相对"替代 critic

对同一个 prompt $x$，旧策略 $\pi_{\theta_{\mathrm{old}}}$ 采样 **G 个回答**组成一组 $\{y_i\}_{i=1}^G$，奖励函数（规则验证器或奖励模型）给每个回答打分 $r(x,y_i)$。然后：

$$\widehat{A}_i = \frac{r(x,y_i) - \mathrm{mean}\left(\{r(x,y_i)\}_{i=1}^G\right)}{\mathrm{std}\left(\{r(x,y_i)\}_{i=1}^G\right)}$$

即：**每个回答的组内相对优势 = 该回答奖励减去组均值、除以组标准差**。整条回答里的所有 token 共享同一个优势。这样就把 PPO 里价值模型负责的"基线"换成了**同 prompt 采样的其他回答**——回答的"好坏"永远是相对的，跟绝对值无关。

### GRPO 的目标函数

$$\mathcal{J}_{\text{GRPO}}(\theta) = \mathbb{E}_{x \sim D, \{y_i\}_{i=1}^G \sim \pi_{\theta_{\mathrm{old}}}(\cdot|x)}\left[\frac{1}{G}\sum_{i=1}^G \frac{1}{|y_i|}\sum_{t=1}^{|y_i|} \min\left(w_{i,t}(\theta)\widehat{A}_i,\ \mathrm{clip}\left(w_{i,t}(\theta), 1-\varepsilon, 1+\varepsilon\right)\widehat{A}_i\right)\right]$$

其中逐 token 的重要性比率：

$$w_{i,t}(\theta) = \frac{\pi_\theta(y_{i,t}|x, y_{i,<t})}{\pi_{\theta_{\mathrm{old}}}(y_{i,t}|x, y_{i,<t})}$$

GRPO 的要素可拆为四块，全部继承自 PPO 但砍掉了 critic：

1. **组采样**：每 question 采 G 个回答（DeepSeekMath 用 64）；
2. **组内归一化优势**：均值/标准差做标准化，全组同分的 batch 无梯度信号；
3. **token 级重要性比率**：PPO 遗产，用于 off-policy 校正；
4. **KL 惩罚**：不再往奖励里减，而是直接加到损失上（对策略与参考模型的 token 级 KL 做截断），稳定长训练。

深读论文就知道，DeepSeekMath 当时的主要贡献其实是数学预训练，GRPO 只是"顺带"提出的 RL 组件——谁也没想到它后来成为一代霸主。

## 四、R1 引爆：GRPO 如何成为推理模型的"订单默认项"

2025 年 1 月，DeepSeek-R1 发布，技术报告明确说：R1-Zero 用 **GRPO + 纯规则奖励（RLVR）**，不靠任何人工标注的思维链，纯 RL 就激发出长思考、自我反思、试错等推理能力。这是**纯 RL 不需要人工推理轨迹的第一次公开证明**。

此后 GRPO 成为事实标准，理由很实在：

- **去掉 critic**：显存和实现成本大降，单卡微调推理模型成为可能；
- **天然匹配可验证奖励**：数学答案比对、单元测试，规则验证器就够了，无需训奖励模型；
- **组内相对**：对奖励绝对值不敏感，天然抗欠拟合/过拟合的方向性偏差。

一套标准技术栈随之固化：**verl / OpenRLHF / TRL / NeMo-RL / Unsloth** 全量支持 GRPO，训练数据用 DAPO-Math 这类可验证题集，奖励用 math_verify 比对 $\boxed{}$ 答案。

## 五、变体大爆炸：2025 年 GRPO 的"版本名"考古

GRPO 走红后，围绕它的不同失效模式，2025 年冒出了一长串变体。读懂它们，你就能预判 GSPO 出场的姿势：

| 变体 | 出场 | 修什么 | 关键手法 |
|------|------|--------|----------|
| **DAPO**（字节+清华） | 2025-03 | 熵崩塌、零梯度组、长度崩塌 | 4 招：Clip-Higher、动态采样、token 级 PG loss、超长奖励整形；Qwen2.5-32B 的 AIME'24 直接到 50 分，比 R1-Zero-Qwen-32B 高且步子少一半 |
| **Dr.GRPO** | 2025 | 完全正确的样本不参与学习、语法垃圾奖励 | 全对样本基线设为组均值；Python 语法错误给惩罚；token 平均替代 group 平均 |
| **REINFORCE++** | 2025 | GRPO 复杂化 | 退回最朴素的 REINFORCE，去掉 clip、去 KL，用 leave-one-out 基线 |
| **RLOO** | 更早(2023) | 无 critic | REINFORCE Leave-One-Out，用组内其他回答均值做基线——实际上是 GRPO 的理论祖先之一 |
| **GFPO**、**lambda-GRPO**、**EDGE-GRPO**、**GAGPO**… | 2025 | 各种极限场景 | 各有侧重，大多在损失权重/基线/采样上做文章 |

有意思的是，**RLOO 其实比 GRPO 更早**（2023 年末），它和 GRPO 都用了"leave-one-out / group-mean 基线"的思想。这说明"无 critic + 组内基线"是那个时期收敛出来的必然方向，GRPO 恰好以最规范的论文形式把它定型了。

## 六、转折：GRPO 的隐患浮出水面

变体这么多恰恰说明 GRPO **不完美**。Qwen 团队在 GSPO 论文里把问题挑明了，三个层次：

### 1. 长训练必出不可逆崩溃

"现有的 RL 算法（如 GRPO）在长期训练中会暴露出严重的不稳定性问题并招致**不可逆转的模型崩溃**，阻碍了通过增加计算获得进一步的性能提升。"（Qwen, 2025）而且一旦崩了，**回滚 checkpoint、调 clip 范围、加长生成长度、换训练题，全都救不回来**。MiniMax-M1 也报告过类似的稳定性问题。

### 2. MoE 上 GRPO 基本训不动

稀疏激活的 MoE 给 token 级重要性比率带来灾难：Qwen3-30B-A3B-Base（48 层）实测，**每次梯度更新后，同一 rollout 样本在新旧策略下激活的专家约有 10% 不一致**。token 级比率 $\pi_\theta(y_{i,t}|...)/\pi_{\theta_{\mathrm{old}}}(y_{i,t}|...)$ 因此剧烈抖动、直接失效，RL 无法正常收敛。Qwen 之前的补救是 **Routing Replay**（缓存旧策略激活的专家路由，在计算重要性比率时"回放"这些路由模式），但要付出额外的内存与通信开销，还限制了 MoE 的真实容量。**GRPO + Routing Replay 才能训 MoE，这是个未经言明的行业秘密**。

### 3. 根因：token 级重要性采样的"误用"

这是 GSPO 论文最深的一刀。重要性采样的原理是：要从目标分布 $\pi_{tar}$ 估计期望，用行为分布 $\pi_{beh}$ 采样的样本加权：

$$\mathbb{E}_{z \sim \pi_{tar}}[f(z)] = \mathbb{E}_{z \sim \pi_{beh}}\left[\frac{\pi_{tar}(z)}{\pi_{beh}(z)} f(z)\right]$$

**关键前提是"对多个样本求平均"（$N \gg 1$）**，重要性权重才完成分布校正。而 GRPO 在每个 token 位置只有一个样本 $y_{i,t}$，却硬套 $\frac{\pi_\theta}{\pi_{\theta_{\mathrm{old}}}}$ 的权重——**单个样本的权重没有分布校正意义，只会注入高方差噪声**。这个噪声随序列长度累积，再被 clip 机制放大，最终引爆模型崩溃。

更深一层的原理是：**优化的单位应该匹配奖励的单位**。奖励是给整条序列的，off-policy 校正却做在 token 级，粒度错配。

## 七、今生：GSPO 的修正——把粒度对齐到序列

2025 年 7 月 24 日，Qwen 团队在 arXiv:2507.18071 发布 **GSPO（Group Sequence Policy Optimization）**，核心洞见一句话：**重要性比率基于序列似然，裁剪、奖励、优化全部在序列层面完成**。

### 序列级重要性比率：一条回答只有一个比率

$$s_i(\theta) = \left(\frac{\pi_\theta(y_i|x)}{\pi_{\theta_{\mathrm{old}}}(y_i|x)}\right)^{\frac{1}{|y_i|}} = \exp\left(\frac{1}{|y_i|}\sum_{t=1}^{|y_i|}\log\frac{\pi_\theta(y_{i,t}|x,y_{i,<t})}{\pi_{\theta_{\mathrm{old}}}(y_{i,t}|x,y_{i,<t})}\right)$$

即：先把整条回答的逐 token log-ratio 求均值（等价于对序列联合似然比开 $|y_i|$ 次方），再取指数，得到**每条回答 1 个比率**。这里的 $\frac{1}{|y_i|}$ 长度归一化有两个作用：**降方差**、把不同长度回答的比率统一到相近数值范围（否则个别 token 的似然变化会被指数放大成天文数字）。

目标函数顺理成章变成序列级聚合：

$$\mathcal{J}_{\text{GSPO}}(\theta) = \mathbb{E}_{x \sim D, \{y_i\}_{i=1}^G \sim \pi_{\theta_{\mathrm{old}}}(\cdot|x)}\left[\frac{1}{G}\sum_{i=1}^G \min\left(s_i(\theta)\widehat{A}_i,\ \mathrm{clip}\left(s_i(\theta), 1-\varepsilon, 1+\varepsilon\right)\widehat{A}_i\right)\right]$$

**注意优势估计 $\widehat{A}_i$ 和 GRPO 完全一样**（组内均值/标准差归一化）——GSPO 没动 GRPO 的相对优势思想，只动了粒度。

一句话对比：**GRPO 一条回答有 T 个比率、T 次裁剪判断；GSPO 一条回答只有 1 个比率、1 次裁剪判断**。

### 梯度视角：为什么不平等权重是祸根

论文做了梯度分析：GRPO 里每个 token 的重要性权重 $w_{i,t}$ 各不相同（可以落在 $(0, 1+\varepsilon]$ 或 $[1-\varepsilon, +\infty)$ 的宽区间），这些**不平等的梯度加权随训练累积**，后果不可预测；GSPO 给同一条回答的所有 token **等权**，权重只属于整条回答，从根上消灭了这个不稳定因素。

### GSPO-token：需要细粒度时的一个优雅退化

多轮 RL 等场景可能想要逐 token 的优势定制，GSPO 给了变体 **GSPO-token**：比率拆成"序列级比率 × 逐 token 概率比"，但逐 token 项用 `stop-gradient`（detach）包住——数值上 $s_{i,t}(\theta)=s_i(\theta)$，**与 GSPO 完全等价**，只是保留了对每个 token 优势 $\widehat{A}_{i,t}$ 的注入接口。想要序列级就全设相同值，想要细粒度就自己给。这是数学上一分钱不花的设计灵活性。

## 八、实验验证：Qwen3-30B-A3B 上的三张图

论文实验基于 Qwen3-30B-A3B-Base 微调的冷启动模型，GRPO 作为基线（为公平对比，GRPO 的 clip 范围调到 0.2/0.27，GSPO 是 3e-4/4e-4——**数量级差两个，因为约束对象完全不同**：GRPO 约束单个 token 概率比，GSPO 约束长度归一化后的序列比率，后者数值天然稳定得多）。

### 1. 训练效率：GSPO 显著更优

在 AIME'24、LiveCodeBench、CodeForces 上，**同等算力 GSPO 全面反超**，且随训练算力增加、题库定期更新、生成长度拉长，性能**持续提升**——这正是"可拓展 RL"的定义。

### 2. 反直觉的裁剪比例悖论

论文图 2 展示了**裁剪比例的玄学**：GSPO 裁剪掉的 token 比例比 GRPO **高两个数量级**（裁剪范围调来调去也改变不了这个量级差），却反而拥有更高的训练效率。这说明 GRPO 的 token 级梯度估计**本质上就是有噪、低效的**——它裁得少是因为它把噪声也当成信号用了；GSPO 裁得多但每次裁的都是"真正 off-policy 的整条回答"，留下来的信号干净可靠。

### 3. MoE：彻底摆脱 Routing Replay

GSPO 只关心序列似然，对单个 token 的似然波动不敏感——**MoE 专家激活的 10% 抖动不再影响它**。实验中 GRPO 离开 Routing Replay 根本训不动 MoE，GSPO 则直接扔掉这个补丁，正常收敛、稳定优化。既省下路由回放的内存/通信开销，又让 MoE 发挥满容量。

## 九、基础设施红利：训推分离的"免重算"神话

GSPO 论文还点出一个工程红利：主流 RL 架构里，训练引擎（Megatron 等）与推理引擎（SGLang/vLLM 等）的**数值精度不一致**，过去必须用训练引擎重算旧策略下的 token 级似然来校正。GSPO 只用**序列级似然**优化，对精度差异的容忍度高得多，**可以直接用推理引擎返回的似然**，省掉训练引擎重算整段。这在 partial rollout、多轮 RL（对话多轮中间各段都要算）、训推分离框架里尤其值钱——Qwen3.5 的技术解析里提到的"Rollout 路由回放 + 训推分离"，正是在这条路上继续基建。

## 十、Qwen3 用脚投票：GSPO 成为旗舰标配

GSPO 论文 2025-07-24 挂 arXiv，7-27 发博客，而 8 月底发布的 **Qwen3 系列（Instruct / Coder / Thinking）RL 全面采用 GSPO**。Qwen 的说法是"GSPO 为最新 Qwen3 模型的卓越性能奠定了算法基础"。后续 **Qwen3.5** 全系列（397B-A17B 等）的后训练同样延续这条路线（后训练性能提升主要归功于 RL 环境和任务扩展，并引入投机采样、Rollout 路由回放等把端到端训练提速 3-5 倍）。

生态侧的落地同样迅速：

- **阿里 ROLL**：开源 RL 框架，GSPO 一键开跑（`importance_sampling: "seq"`）；
- **Unsloth**：把 GSPO 实现为 GRPO config 的 `importance_sampling_level = "sequence"`，一行开启；
- **inclusionAI/AReaL**、**veRL-Omni** 等把 GSPO 纳入算法矩阵；
- **社区复现**：agentic-rl-lab 用 PyTRIO 对 Qwen3.5-4B 做 100 步 LoRA 微调复现 GSPO，**AIME25 Pass@12 提升 6.66 个百分点，格式遵循率从 47.5% 升到 99.44%**——算法改动极小（只动粒度），收益立竿见影；
- 长上下文方向：2026 年的 GEAR 论文（证据感知 RL）也直接用 GSPO 训练 Qwen3.5 做长上下文推理，比标准 RL 平均高 4.6 分。

## 十一、2026 年：GRPO 的理论"洗白"与 GSPO 的哲学归属

有趣的是，2026 年出现了一批给 **GRPO 正名**的理论工作，回头看 GSPO 的分量更清楚了：

- **U-statistic 视角**（arXiv:2603.01162）：证明 GRPO 的策略梯度本质是一个 **U-统计量**，由此得到其 MSE 表征、有限样本误差界与次优性渐近分布；结论是 **GRPO 渐近等价于一个拥有 oracle 价值函数的策略梯度算法**，在一大类策略梯度算法中渐近最优，并给出选择最优组大小的普适 scaling law。翻译成大白话：GRPO 去掉 critic 不但省内存，理论上还**不亏**——组内相对估计在样本量足够时自己长出了"价值函数"。
- **Success Amplification**（ICML 2026）：证明 GRPO 的 mean+variance 归一化等价于隐式的对比损失（对比样本来自旧策略），并导出成功率遵循的递推关系——**成功率单调放大到超过参考水平**，为"为什么 RLVR 越训越强"给出了动力学解释。
- **Path of Least Resistance**（arXiv:2510.21853）：GSPO、DAPO、REINFORCE++ 三种算法学到的都是"先易后难"的分阶段路径，说明 leniency 是策略优化的普适属性。

把这些拼起来，GSPO 的哲学位置就清楚了：**GRPO 的"组内相对优势"是对的（理论已证渐近最优），错的是实现里的 token 级 off-policy 校正**。GSPO 保留了被理论背书的那部分，修正了被实证打脸的那部分——它不是 GRPO 的对手，而是 GRPO 的"2.0 工程版"，用序列粒度重新统一了"奖励单位"与"优化单位"。

## 十二、终极对比表

| 维度 | GRPO (DeepSeekMath 2024) | GSPO (Qwen 2025) |
|------|--------------------------|------------------|
| 出身 | DeepSeek，arXiv:2402.03300 | Qwen 团队，arXiv:2507.18071 |
| 成名作 | DeepSeek-R1 / R1-Zero | Qwen3 Instruct/Coder/Thinking |
| 优化粒度 | token 级 | 序列级（与奖励粒度一致） |
| 重要性比率 | 每 token 一个概率比 | 每条回答 1 个（序列似然开 $|y_i|$ 次方） |
| 裁剪 | 逐 token 裁剪 | 整条回答一次裁剪 |
| 优势估计 | 组内均值/std 归一化 | **与 GRPO 完全相同** |
| 目标函数 | PPO 风格 min+clip，token 聚合 | min+clip，序列聚合 |
| 长度归一化 | 无 | 有（$\frac{1}{\|y_i\|}$），降方差+统一量纲 |
| 长训练稳定性 | 长期训练不可逆崩溃 | 稳定，可随算力持续提升 |
| MoE 支持 | 需要 Routing Replay 才能收敛 | 天然稳定，无需补丁 |
| 方差特性 | token 权重高方差噪声累积 | 序列级估计显著降方差 |
| 裁剪比例 | 低（但噪声混入信号） | 高两个数量级（但裁得准） |
| 基础设施 | 需训练引擎重算 token 似然 | 可直接用推理引擎似然（精度容忍高） |
| 细粒度扩展 | token 级天然可给 | GSPO-token（数值等价+保留接口） |
| 生态 | TRL/verl/OpenRLHF/NeMo/Unsloth 全量 | ROLL/Unsloth/AReaL/veRL-Omni + 社区复现 |

## 十三、给实践者的三条建议

1. **复现/自训推理模型，GSPO 是当前最稳的起点**：改动量只有几行（把逐 token 重要性比率换成序列级、聚合方式换成 sequence 级），但换来了 MoE 兼容和长训稳定。Unsloth 一行、ROLL 一个配置项即可。
2. **别被"裁剪比例差两个数量级"吓到**：clip 范围必须跟着比率定义走，GSPO 的 3e-4/4e-4 和 GRPO 的 0.2/0.27 完全不同维，直接复用 GRPO 的经验值会出事。
3. **GSPO 不解决 RL 的全部问题**：动态采样（DAPO）、长度偏置、奖励整形（Dr.GRPO 的语法惩罚）、熵控制这些工程件依然是正交需求。2026 年的主流做法是 GSPO/DAPO 打底 + 任务专属奖励整形 + 动态采样组合使用。

## 十四、结语：一条从"省内存"到"对齐粒度"的进化链

回看整条线：PPO 用 value function 做逐 token 基线 → GRPO 用组内相对替代 critic（省内存、适合可验证奖励，但留下 token 级 off-policy 校正的隐患）→ 变体大爆炸逐一打补丁 → GSPO 一把梭把粒度对齐到序列（挖出根因：单位不匹配）→ 2026 理论把 GRPO 的相对优势思想合法化，把 GSPO 定位为"思想正确、实现纠偏"的 2.0。

对读者而言，GRPO 与 GSPO 的最佳关系不是"谁取代谁"，而是**同一思想的两次成熟**：第一次解决了"要不要 critic"，第二次解决了"在哪个粒度上做校正"。下一个变量已经不远——当奖励从"整条回答打分"走向"证据片段打分"（GEAR）、"多步 Agent 交互逐轮打分"时，"单位匹配"原则会再次把粒度推向更细或更动态的方向。这正是这篇"前世今生"最值得留意的启示：**算法的演进，本质上是在反复追问"学习信号到底附着在哪一个单位上"**。