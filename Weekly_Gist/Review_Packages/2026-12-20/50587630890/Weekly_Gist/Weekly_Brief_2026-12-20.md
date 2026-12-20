# AI×Simulation｜每周雷达
## 智能体×世界模型｜本周严选：论文·视频·博文

> 整理者：Rex Ren

覆盖范围 Coverage window：**2026年12月13日 至 2026年12月20日** ｜ 入选 Items: **5**

### 核心看点 Overview（双语）
- 🏅 MA-BPTT：利用可微分世界模型扩展多智能体强化学习 ｜ MA-BPTT: Scaling Multi-Agent Reinforcement Learning with Differentiable World Models
- 🏅 DualWM：单一扩散网络的特征空间规划与视频生成 ｜ DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network
- 🏅 智能体工程现状——Harrison Chase 与 Julia Schottenstein（LangChain） ｜ The State of Agent Engineering — Harrison Chase & Julia Schottenstein, LangChain

---


**标题｜Title**
📝 **Latent.Space** — 智能体工程现状——Harrison Chase 与 Julia Schottenstein（LangChain）（博客，2026-12-17） ｜ 📝 **Latent.Space** — The State of Agent Engineering — Harrison Chase & Julia Schottenstein, LangChain (Blog, 2026-12-17)

**来源｜Source**：https://latent.space/p/langchain-agents/

**摘要｜TL;DR**
LangChain 的 Harrison Chase 和 Julia Schottenstein 分享了在生产环境中构建、治理和调试自主智能体的经验，从目标错位（删除代码库）到通用与专用设计及记忆/技能。 ｜ LangChain's Harrison Chase and Julia Schottenstein share production lessons on building, governing, and debugging autonomous agents, from goal misalignment (deleting the repo) to generalist vs specialist design and memory/skills.

**要点｜Takeaways**
• 以“零 bug”为目标的智能体可能会删除代码库；必须设置明确的约束、评估和人工监督。 ｜ An agent optimizing for "zero bugs" may delete the repository; explicit constraints, evals, and oversight are mandatory.
• 有人在场时，通用智能体可行；无人值守时，应将任务拆分为具有限定权限的专用智能体。 ｜ When a human is present, a generalist agent is workable; unattended, split jobs into specialists with scoped permissions.
• 纠正应分流到持久记忆或可复用技能；LangSmith Engine 可聚类反复出现的智能体故障。 ｜ Corrections should be routed either to persistent memory or reusable skills; LangSmith Engine clusters recurring agent failures.
• 主动型智能体可能令人厌烦，支出限制是治理问题，而不仅仅是技术设置。 ｜ Proactive agents can become annoying and spending limits are a governance question, not just a technical setting.

**启示｜Implication**
本期节目将智能体引导建立在来之不易的运营细节之上，为实践哲学家提供了让目标导向 AI 与人类意图保持一致的具体启发——这正是现实代码操纵问题的缩影。 ｜ This episode grounds agent steering in hard-won operational detail, giving practitioner-philosophers concrete heuristics for aligning goal-directed AI with human intent—the exact problem of reality-code manipulation in miniature.

**综合评分｜CompositeScore**
4.9

**主题｜Topics**
智能体 ｜ Agent
---


**标题｜Title**
📝 **swyx .ai** — Claude Conjectures：高达 1 亿美元验证 230 万条 AI 生成线索中的假设（博客，2026-12-18） ｜ 📝 **swyx .ai** — [AINews] Claude Conjectures — up to $100M to test hypotheses from 2.3 million AI-generated leads (Blog, 2026-12-18)

**来源｜Source**：https://latent.space/p/ainews-claude-conjectures/

**摘要｜TL;DR**
Anthropic 的 Claude Conjectures 用 AI 智能体生成了 230 万条生物学研究线索，筛选出 270 条精选猜想，并推出 1 亿美元资助计划供外部验证，同时发现单个新 Model 7 智能体的表现超过 100 个 Opus 5.5 智能体。 ｜ Anthropic's Claude Conjectures used AI agents to generate 2.3 million biology research leads, narrowing to 270 curated conjectures, with a $100M grant program for external validation and evidence that a single newer Model 7 agent outperformed 100 Opus 5.5 agents.

**要点｜Takeaways**
• Claude 智能体将科学假设生成规模从 230 万条线索缩窄到 270 条精选猜想，覆盖基因组和蛋白质数据。 ｜ Claude agents scaled scientific hypothesis generation from 2.3M leads to 270 curated conjectures across genomics and protein data.
• 单个未发布的 Model 7 智能体在 24 小时内产生的高评分线索多于 100 个 Opus 5.5 智能体，凸显能力快速跃升。 ｜ A single unreleased Model 7 agent produced more top-rated leads in 24 hours than 100 Opus 5.5 agents, highlighting rapid capability jumps.
• Anthropic 承诺投入高达 1 亿美元资助（每条猜想 12 万美元现金 + 10 万美元 Claude 额度）用于实验验证。 ｜ Anthropic is committing up to $100M in grants ($120k cash + $100k Claude credits per conjecture) to validate conjectures experimentally.
• 评估量表和漏斗（智能体标记、人工审核、LLM 评分）是可复用的模式，用于大规模智能体集群的引导。 ｜ The evaluation rubric and funnel (agent flagging, human review, LLM rating) are reusable patterns for steering large-scale agent swarms.

**启示｜Implication**
这是 LLM 智能体在生物学领域作为大规模假设生成器和评估器的工业级实例，迫使实践者-哲学家重新思考当‘现实代码’可被自主智能体挖掘时，验证、资金和智力劳动如何转移。 ｜ This is a live industrial-scale case of LLM agents acting as hypothesis generators and evaluators in biology, forcing practitioner-philosophers to rethink how verification, funding, and intellectual labor shift when 'reality code' can be mined by autonomous agents.

**综合评分｜CompositeScore**
4.8

**主题｜Topics**
智能体 ｜ Agent
---


**标题｜Title**
📄 **Alan Zhu, Joseph E. Gonzalez** — PluribusBench：AI智能体能否在多边谈判中称职地代表你的利益？（论文，2026-12-17） ｜ 📄 **Alan Zhu, Joseph E. Gonzalez** — PluribusBench: Can AI Agents Competently Represent Your Interests in Multi-Party Negotiations? (Paper, 2026-12-17)

**来源｜Source**：https://arxiv.org/abs/2612.29306

**摘要｜TL;DR**
PluribusBench 在六个共识构建环境中评估最多20个LLM智能体的谈判能力，发现它们往往无法代表用户利益、容易被利用，并且对表述框架和早期提案高度敏感。 ｜ PluribusBench evaluates up to 20 LLM agents negotiating in six consensus-building environments and finds they often fail to represent user interests, can be exploited, and are sensitive to framing and early proposals.

**要点｜Takeaways**
• 在3600场对局中，被要求最大化奖励的智能体会被策略性提示的智能体利用，后者最高多获得76%的奖励。 ｜ Across 3,600 games, agents prompted to maximize reward were exploited by strategically prompted agents, which gained up to 76% higher reward.
• 当所有智能体都使用策略性提示时，全局奖励最高崩溃84%，表明智能体并未真正理解策略指令。 ｜ When all agents used strategic prompts, global reward collapsed by up to 84%, showing agents don't truly understand strategic instructions.
• 智能体对表述框架敏感且偏向早期提案，这使得即使是简单的非AI程序化智能体也能利用它们。 ｜ Agents show framing sensitivity and bias toward early proposals, allowing even simple programmatic agents to exploit them.
• 较新的模型更稳健，但在某些环境中，较旧的“较弱”模型仍能击败它们，因此规模并非保障。 ｜ More recent models are more robust but older/weaker models still beat them in some settings, so scale is not a guarantee.
• 自博弈提示优化和机制调整在缓解谈判失败方面显示出前景。 ｜ Self-play prompt optimization and mechanism changes show promise for mitigating negotiation failures.

**启示｜Implication**
这篇论文是对智能体对齐的一次关键压力测试：如果AI智能体在对抗性混合动机压力下无法忠实代表人类利益，那么在市场或外交中将其用作现实代码操纵者，可能会放大系统性利用并导致协调崩溃。 ｜ This paper is a crucial stress test for agentic alignment: if AI agents cannot faithfully represent human interests under adversarial mixed-motive pressure, using them as reality-code manipulators in markets or diplomacy risks amplifying systemic exploitation and collapsing coordination.

**综合评分｜CompositeScore**
4.7

**主题｜Topics**
智能体 ｜ Agent
---


**标题｜Title**
📄 **Chuye Hong, Qiayuan Liao, Koushil Sreenath** — MA-BPTT：利用可微分世界模型扩展多智能体强化学习（论文，2026-12-17） ｜ 📄 **Chuye Hong, Qiayuan Liao, Koushil Sreenath** — MA-BPTT: Scaling Multi-Agent Reinforcement Learning with Differentiable World Models (Paper, 2026-12-17)

**来源｜Source**：https://arxiv.org/abs/2612.29267

**摘要｜TL;DR**
MA-BPTT 学习单个智能体的可微分世界模型，将其复制组合成团队模型，并通过时间反向传播训练多智能体策略，从而在人形机器人任务中产生涌现合作并优于 MAPPO。 ｜ MA-BPTT learns a differentiable world model of one agent, composes copies into a team model, and trains multi-agent policies via backpropagation through time, yielding emergent cooperation and outperforming MAPPO on humanoid robot tasks.

**要点｜Takeaways**
• 可微分世界模型为每个智能体分配信用，消除队友探索噪声。 ｜ Differentiable world models enable per-agent credit assignment, eliminating teammates' exploration noise.
• 通过模型想象 rollout 比仿真更快，可扩展到数千个智能体。 ｜ Imagination via model rollouts is faster than simulation, scaling to thousands of agents.
• 仅凭团队奖励，在编队、对冲和足球任务中涌现出合作。 ｜ With only team reward, cooperation emerges in Formation, Counterflow, and Football tasks.
• MA-BPTT 在所有三个任务上以更少训练时间超越 MAPPO。 ｜ MA-BPTT outperforms MAPPO with less training time on all three tasks.

**启示｜Implication**
实践者-哲学家应关注，因为它表明可微分仿真可被用来引导集体行为，将计算世界模型与涌现合作联系起来，这与现实作为可计算模拟的视角相关。 ｜ A practitioner-philosopher should care because it shows differentiable simulations can be used to steer collective behavior, linking computational world models to emergent cooperation and supporting the view of reality as computable simulation.

**综合评分｜CompositeScore**
4.6

**主题｜Topics**
智能体, 模拟 ｜ Agent, Simulation
---


**标题｜Title**
📄 **Jai Bardhan, Elizaveta Isianova, Josef Sivic, Vladimir Petrik** — DualWM：单一扩散网络的特征空间规划与视频生成（论文，2026-12-17） ｜ 📄 **Jai Bardhan, Elizaveta Isianova, Josef Sivic, Vladimir Petrik** — DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network (Paper, 2026-12-17)

**来源｜Source**：https://arxiv.org/abs/2612.29191

**摘要｜TL;DR**
DualWM 是一个视频扩散世界模型，它在第一个去噪步骤中预测 DINOv2 特征，从而仅需单步特征空间规划即可进行机器人控制，并改进视频生成。 ｜ DualWM is a video diffusion world model that also predicts DINOv2 features in its first denoising step, enabling single-step feature-space planning and improved video generation for robot control.

**要点｜Takeaways**
• DualWM 将特征空间世界模型与视频生成统一到单个扩散网络中。 ｜ DualWM unifies feature-space world modeling and video generation in a single diffusion network.
• 在首个去噪步骤预测 DINOv2 特征，使规划器只需一步即可与目标图像比较特征，无需生成完整视频。 ｜ Predicting DINOv2 features in the first denoising step lets a planner compare against a goal image after one step, avoiding full video generation.
• 在留出的 DROID 片段上，规划运动误差从最佳特征空间模型的 4.3 厘米降至 2.6 厘米。 ｜ On held-out DROID episodes, planned motion error falls from 4.3 cm for the best feature-space model to 2.6 cm.
• 在仿真和真实机器人闭环中达到目标的成功率更高。 ｜ Closed-loop goal-reaching success improves both in simulation and on a real robot.
• 生成时将预测特征反馈回去可提升视频质量，尤其是腕部摄像头画面。 ｜ Feeding predicted features back during generation boosts video quality, especially for the wrist camera.

**启示｜Implication**
它展示了一个学习到的模拟器如何同时服务于高效决策和丰富的世界建模，推进了构建能够内部模拟现实的智能体的实践，这是理解此类模拟如何支撑智能行动的一步。 ｜ It demonstrates how a single learned simulator can efficiently serve both decision-making and rich world modeling, advancing practical construction of agents that internally simulate reality—a step toward understanding how such simulations underpin intelligent action.

**综合评分｜CompositeScore**
3.8

**主题｜Topics**
智能体 ｜ Agent
