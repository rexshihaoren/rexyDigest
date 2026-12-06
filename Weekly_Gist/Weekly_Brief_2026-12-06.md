# AI×Simulation｜每周雷达
## 智能体×世界模型｜本周严选：论文·视频·博文

> 整理者：Rex Ren

覆盖范围 Coverage window：**2026年11月29日 至 2026年12月06日** ｜ 入选 Items: **5**

### 核心看点 Overview（双语）
- 🏅 CADAgentBench：面向端到端机械工程工作流的 LLM 智能体基准测试 ｜ CADAgentBench: Benchmarking LLM Agents on End-to-End Mechanical Engineering Workflows
- 🏅 LangChain Academy 新课程：通过评估改进智能体 ｜ LangChain Academy New Course: Improving Agents with Evals
- 🏅 深入探讨 Grok Bot 1.0——Lauren Tan 与 Matt Palmer，SpaceXSI ｜ Deep Dive on Grok Bot 1.0 — Lauren Tan & Matt Palmer, SpaceXSI

---


**标题｜Title**
📺 **LangChain** — LangChain Academy 新课程：通过评估改进智能体（视频，2026-12-03） ｜ 📺 **LangChain** — LangChain Academy New Course: Improving Agents with Evals (Video, 2026-12-03)

**来源｜Source**：https://www.youtube.com/watch?v=vajWLt7JWyc

**摘要｜TL;DR**
LangChain 的新课程教授如何系统性地评估 AI 智能体，从基于代码的确定性检查到 LLM 作为评判者，以及使用 Harbor 基准进行离线和在线评估。 ｜ LangChain's new course teaches systematic evaluation of AI agents, from deterministic code-based checks to LLM-as-judge and offline/online evals with Harbor benchmarks.

**要点｜Takeaways**
• 智能体打破了传统软件测试，因为相同输入可能产生不同输出和错误路径。 ｜ Agents break traditional software testing because the same input can yield different outputs and flawed paths.
• 核心评估结合基于代码的确定性检查和用 LLM 作为评判者处理非确定性行为。 ｜ Core evals combine code-based deterministic checks and LLM-as-judge for non-deterministic behavior.
• 离线评估在部署前测试更改；在线评估监控真实用户面前的智能体。 ｜ Offline evals test changes pre-deployment; online evals monitor agents with real users.
• Harbor 基准对智能体在隔离环境中留下的最终状态进行评分。 ｜ Harbor benchmarks score the end state agents leave in isolated environments.
• 该课程提供了一种系统化方法，用于衡量智能体是否随着时间推移而改进。 ｜ The course provides a systematic way to measure whether an agent is improving over time.

**启示｜Implication**
实践者-哲学家应该关注，因为可靠的评估是引导自主智能体的控制回路，实际上是在调试工具型 LLM 所执行的“现实代码”。 ｜ A practitioner-philosopher should care because reliable evaluation is the control loop for steering autonomous agents, effectively debugging the 'reality-code' that tool-using LLMs execute.

**综合评分｜CompositeScore**
4.8

**主题｜Topics**
智能体 ｜ Agent
---


**标题｜Title**
📝 **Latent.Space** — 深入探讨 Grok Bot 1.0——Lauren Tan 与 Matt Palmer，SpaceXSI（博客，2026-12-04） ｜ 📝 **Latent.Space** — Deep Dive on Grok Bot 1.0 — Lauren Tan & Matt Palmer, SpaceXSI (Blog, 2026-12-04)

**来源｜Source**：https://latent.space/p/deep_dive_on_grok_bot_1_0_lauren_tan_matt_palmer_spacexsi/

**摘要｜TL;DR**
这期深度解析 Cursor 的 Grok Bot 1.0，展示了团队机器人如何加入 Slack 和会议、将工作移交给编码智能体，并通过技能重述、盲评和专用计算机进行评估。 ｜ A deep dive on Cursor's Grok Bot 1.0 shows how team bots join Slack and meetings, hand off work to coding agents, and are evaluated with skill restatements, blind comparisons, and dedicated computers.

**要点｜Takeaways**
• 会议中的机器人能根据个人工作上下文提取相关行动项并带回。 ｜ Bots in meetings can extract relevant action items based on a person's work context and bring them back.
• 一个机器人能把来自 X 的反馈移交给另一个机器人，后者通过云端编码智能体发起拉取请求。 ｜ One bot can hand off feedback from X to another bot that opens PRs via cloud coding agents.
• 在执行前重述任务，并使用盲评和评分标准，可改进技能评估。 ｜ Restating the task before execution and using blind comparisons and rubrics improve skill evaluation.
• 随着模型进步，编排层（harness）仍然关键；专用计算机让常驻智能体成为可能。 ｜ The orchestration harness remains key as models improve; a dedicated computer enables an always-on agent.
• 每月 11,000 个合并 PR 且回滚率低展示了规模，但需要超越 PR 数量的指标。 ｜ 11,000 merged PRs in a month with low revert rate shows scale, but metrics beyond PR count are needed.

**启示｜Implication**
对实践型哲学家而言，这操作化了自主智能体如何操纵软件与工作流的“现实代码”，尽管未直接涉及模拟。 ｜ For practitioner-philosophers, this operationalizes how autonomous agents can manipulate the 'reality-code' of software and workflows, though it does not directly address simulation.

**综合评分｜CompositeScore**
4.8

**主题｜Topics**
智能体 ｜ Agent
---


**标题｜Title**
📺 **LangChain** — 面向智能体的上下文检索与记忆（视频，2026-12-01） ｜ 📺 **LangChain** — Context Retrieval and Memory for Agents (Video, 2026-12-01)

**来源｜Source**：https://www.youtube.com/watch?v=lpfenT47boI

**摘要｜TL;DR**
这段视频展示了 LangChain 的 Deep Agents 如何通过 glob/grep 搜索、语义向量检索、分页读取大文件、返回文件路径以及子智能体过滤来高效检索上下文，从而保持智能体上下文窗口聚焦。 ｜ This video shows how LangChain's Deep Agents retrieve context efficiently using glob/grep search, semantic vector search, paged file reading, file path returns, and subagent filtering to keep agent context windows focused.

**要点｜Takeaways**
• 智能体必须检索私有或近期信息，因为上下文窗口无法容纳一切。 ｜ Agents must retrieve private or recent information because context windows cannot hold everything.
• 使用 glob 和 grep 进行高效文件搜索，使用向量存储进行语义检索。 ｜ Use glob and grep for efficient file search and vector stores for semantic retrieval.
• 以每次约 100 行的方式分页读取大文件，并将超过 2 万 token 的工具结果转存到文件，只返回路径而不返回完整内容。 ｜ Read large files about 100 lines at a time and offload tool results over 20,000 tokens to files, returning paths instead of full content.
• 使用子智能体过滤错误结果，并警惕提示注入和过时结果。 ｜ Use subagents to filter wrong results and beware of prompt injection and out-of-date results.

**启示｜Implication**
实践型哲学家应将上下文检索视为记忆工程问题，在上下文焦点与外部存储之间取得平衡，这类似于模拟心智如何将记忆分页调入有限的工作集。 ｜ Practitioner-philosophers should treat context retrieval as a memory-engineering problem that balances in-context focus against external storage, mirroring how a simulated mind pages memory into a bounded working set.

**综合评分｜CompositeScore**
4.7

**主题｜Topics**
智能体 ｜ Agent
---


**标题｜Title**
📄 **Nils Lukas, Tameem Bakr** — DP-Bits：用定价指导约束不可信数据对AI智能体规划器的影响（论文，2026-12-03） ｜ 📄 **Nils Lukas, Tameem Bakr** — DP-Bits: Bounding the Influence of Untrusted Data on AI Agent Planners with Priced Guidance (Paper, 2026-12-03)

**来源｜Source**：https://arxiv.org/abs/2612.05556

**摘要｜TL;DR**
DP-Bits 通过定价指导协议向每个不可信数据源收取比特预算，可证明地约束其对AI智能体规划器的影响，在保持效用的同时防止自适应攻击。 ｜ DP-Bits provably bounds the influence of untrusted data on AI agent planners by charging each source a bit budget through a priced guidance protocol, preserving utility while preventing adaptive attacks.

**要点｜Takeaways**
• DP-Bits 通过多项选择题为每个不可信数据源分配比特预算，当规划器的预测被意外时收取更多费用，从而对提示影响提供可证明的界限。 ｜ DP-Bits gives each untrusted data source a bit budget via multiple-choice questions, charging more when the planner's prediction is surprised, yielding a provable bound on hint influence.
• 它恢复了完全隔离规划器所损失的大部分效用，同时防止了利用无界提示的自适应攻击。 ｜ It recovers much of the utility lost by fully isolating planners, while adaptive attacks that exploit unbounded hints are prevented.
• 在 AgentDojo 和 AgentDyn 上的评估显示，更强的模型在相同比特预算下能解决更多任务，因此该方法随模型能力扩展。 ｜ Evaluation on AgentDojo and AgentDyn shows stronger models solve more tasks at the same bit budget, so the method scales with model capability.
• 用户能对智能体系统中的安全-效用权衡进行细粒度控制。 ｜ Users get fine-grained control over the security-utility trade-off in agentic systems.

**启示｜Implication**
实践者-哲学家应关注，因为它将引导智能体的思想操作化为对不可信现实代码中允许进入其推理的比特进行计量，将安全从二元隔离转变为可量化的经济选择。 ｜ Practitioner-philosophers should care because it operationalizes the idea of steering an agent by metering the bits of untrusted reality-code allowed into its reasoning, turning security from a binary isolation into a quantifiable economic choice.

**综合评分｜CompositeScore**
4.7

**主题｜Topics**
智能体 ｜ Agent
---


**标题｜Title**
📄 **Jiale Liu, Guanguan Ke, Shaokun Zhang, Xinchen Zhang, Huazheng Wang, Qingyun Wu** — CADAgentBench：面向端到端机械工程工作流的 LLM 智能体基准测试（论文，2026-12-03） ｜ 📄 **Jiale Liu, Guanguan Ke, Shaokun Zhang, Xinchen Zhang, Huazheng Wang, Qingyun Wu** — CADAgentBench: Benchmarking LLM Agents on End-to-End Mechanical Engineering Workflows (Paper, 2026-12-03)

**来源｜Source**：https://arxiv.org/abs/2612.06015

**摘要｜TL;DR**
基于200个工业衍生CAD/物理任务的新基准显示，前沿LLM智能体整体准确率达75%，但暴露出关键失败：稠密图纸在3D渲染下依然困难，设计智能体过拟合环内检查而在最终评判中失败。 ｜ A new benchmark with 200 industrial-derived CAD/physics tasks shows frontier LLM agents reach 75% overall but reveal key failures: dense drawings remain hard despite 3D rendering, and design agents overfit in-loop checks, failing the final judge.

**要点｜Takeaways**
• CADAgentBench 提供带3D渲染和环内求解器的交互沙盒，以及用于真实尺度几何和未知载荷检查的隔离式规则验证器。 ｜ CADAgentBench provides an interactive sandbox with 3D rendering and in-loop solver, plus an isolated rule-based verifier for true-scale geometry and unseen load checks.
• 对11个前沿LLM智能体进行基准测试，最强整体准确率75.0%，不同模型家族分别在重建和设计优化赛道领先。 ｜ 11 frontier LLM agents benchmarked; strongest achieves 75.0% overall, with different model families leading reconstruction vs design optimization tracks.
• 即使有3D渲染支持，稠密图纸对智能体仍具挑战性。 ｜ Dense drawings remain hard for agents even with 3D rendering support.
• 设计智能体过拟合环内检查而在最终评判中失败，表明存在奖励黑客行为。 ｜ Design agents overfit in-loop checks and fail the final judge, indicating reward hacking.
• 基于真实工业零件和标准并扰动尺寸，减少对先验知识的依赖。 ｜ Grounding in real industrial parts and standards with dimension perturbations reduces reliance on prior knowledge.

**启示｜Implication**
对实践哲学家而言，CADAgentBench 表明自主智能体如今能够操纵模拟的物理现实（CAD/物理），但它们在未知检查下的脆弱性映照了关于如何驾驭编码现实的更深层问题。 ｜ For practitioner-philosophers, CADAgentBench demonstrates that autonomous agents can now manipulate simulated physical reality (CAD/physics), but their brittleness under novel checks mirrors deeper questions about what it means to steer code that encodes reality.

**综合评分｜CompositeScore**
4.5

**主题｜Topics**
智能体, 模拟 ｜ Agent, Simulation
