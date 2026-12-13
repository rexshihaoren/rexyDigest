# AI×Simulation｜每周雷达
## 智能体×世界模型｜本周严选：论文·视频·博文

> 整理者：Rex Ren

覆盖范围 Coverage window：**2026年12月06日 至 2026年12月13日** ｜ 入选 Items: **5**

### 核心看点 Overview（双语）
- 🏅 DriveVerse：面向生成、模拟与评估的智能体驾驶世界建模 ｜ DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation
- 🏅 PersistentMem：面向长时程视频世界模型的持续3D记忆 ｜ PersistentMem: Continual 3D Memory for Long-Horizon Video World Models
- 🏅 [AINews] GPT-6.3 Astra：OpenAI 11周年献礼，更智能、单任务成本降低3倍、原生音视频、3D渲染出色、持久模式 ｜ [AINews] GPT-6.3 Astra: OpenAI's 11th Birthday gift is smarter, 3x cheaper cost per task, native audio/video, incredible at 3D rendering, persistent mode

---


**标题｜Title**
📝 **swyx .ai** — [AINews] GPT-6.3 Astra：OpenAI 11周年献礼，更智能、单任务成本降低3倍、原生音视频、3D渲染出色、持久模式（博客，2026-12-12） ｜ 📝 **swyx .ai** — [AINews] GPT-6.3 Astra: OpenAI's 11th Birthday gift is smarter, 3x cheaper cost per task, native audio/video, incredible at 3D rendering, persistent mode (Blog, 2026-12-12)

**来源｜Source**：https://latent.space/p/ainews-template-substack-style-c0d3c3f9f64c1b07/

**摘要｜TL;DR**
OpenAI 发布 GPT-6.3 Astra，速度更快、成本降低 3 倍，拥有 1M 上下文、原生音视频和 24 小时持久推理模式，独立评测确认其顶级智能体编码与成本效率。 ｜ OpenAI's GPT-6.3 Astra launch introduces a faster, 3x cheaper model with 1M context, native audio/video, and a 24-hour persistent reasoning mode, with independent evals confirming top-tier agentic coding and cost efficiency.

**要点｜Takeaways**
• GPT-6.3 Astra 以约 3 倍更低单任务成本和 6 倍更少输出 token 提供最先进的智能体编码能力，超越 Anthropic Fable。 ｜ GPT-6.3 Astra delivers state-of-the-art agentic coding at roughly 3x lower cost per task and 6x fewer output tokens than Anthropic's Fable.
• 持久模式支持最长 24 小时自主工作，提升难题解决率，但 token 使用量加倍且需可验证检查。 ｜ Persistent mode enables up to 24 hours of autonomous work, improving hard problem solve rates but doubling token use and requiring verifiable checks.
• 原生音频和视频 token 支持带说话人标签和高分辨率帧检查的多模态智能体交互。 ｜ Native audio and video tokens allow multimodal agent interactions with speaker labels and high-resolution frame inspection.
• 独立评测将其列为 Artificial Analysis 智能指数第 2、Vals 指数第 1，机器人和代码审查大幅提升。 ｜ Independent evals place it #2 on Artificial Analysis Intelligence Index and #1 on Vals Index, with major gains in robotics and code review.
• API 定价维持 6.2 水平但长上下文有附加费；实践者应从高努力度开始并使用会失败的检查。 ｜ API pricing remains at 6.2 levels with long-context surcharges; practitioners should start at high effort and use failing checks.

**启示｜Implication**
对于构建自主智能体的实践者，GPT-6.3 Astra 的成本效率与持久自主性迫使本周重新评估智能体编排、评测循环与多模态工具使用。 ｜ For practitioners building autonomous agents, GPT-6.3 Astra's cost-efficiency and persistent autonomy force a reassessment of agent orchestration, evaluation loops, and multimodal tool use this week.

**综合评分｜CompositeScore**
4.8

**主题｜Topics**
智能体 ｜ Agent
---


**标题｜Title**
📺 **LangChain** — LangSmith 托管智能体：构建并部署持久化智能体（视频，2026-12-09） ｜ 📺 **LangChain** — LangSmith Managed Agents: Build and Deploy Persistent Agents (Video, 2026-12-09)

**来源｜Source**：https://www.youtube.com/watch?v=-sltx43yKww

**摘要｜TL;DR**
LangSmith 托管智能体提供了一个托管平台，用于构建、部署和改进持久化自主智能体，内置记忆、调度、认证和追踪，并演示了一个能从纠正中学习并自我调度的客户发现智能体。 ｜ LangSmith Managed Agents offers a managed platform for building, deploying, and improving persistent autonomous agents with built-in memory, scheduling, authentication, and tracing, demonstrated via a customer discovery agent that learns from corrections and self-schedules.

**要点｜Takeaways**
• LangSmith 托管智能体包含 Deep Agents 运行框架和 Agent Server，可处理长时任务和持久状态。 ｜ LangSmith Managed Agents includes Deep Agents harness and Agent Server, handling long-running tasks and persistent state.
• 智能体可在 Studio 中用自然语言提示构建，然后通过跨运行持续存在的记忆进行纠正。 ｜ Agents can be built in Studio via plain-language prompts, then corrected through memory that persists across runs.
• 演示展示了添加自我调度和夜间“做梦”任务，使智能体能够主动行动。 ｜ The demo shows adding self-scheduling and a nightly 'dreaming' job, enabling proactive agent behavior.
• 托管智能体可运行在 LangSmith Cloud、带 BYOC 的私有云或自托管环境，具备多人认证和完整追踪。 ｜ Managed Agents runs on LangSmith Cloud, private cloud with BYOC, or self-hosted, with multiplayer auth and full tracing.
• 资源包括快速入门和 Persistent Agent 模板，便于立即进行代码级采用。 ｜ Resources include a quickstart and Persistent Agent template for immediate code-level adoption.

**启示｜Implication**
对于实践型哲学家而言，该平台降低了持久化、自我改进智能体的基础设施门槛，使关注点转向具有记忆、调度和持续行动能力的智能体在可计算现实中的行为与哲学意涵。 ｜ For practitioner-philosophers, this platform lowers the infrastructure barrier to persistent, self-improving agents, shifting focus to the behavioral and philosophical implications of agents that can remember, schedule, and act continuously within a computable reality.

**综合评分｜CompositeScore**
4.8

**主题｜Topics**
智能体 ｜ Agent
---


**标题｜Title**
📺 **Hamel Husain** — 如何利用用户反馈改进AI智能体（视频，2026-12-11） ｜ 📺 **Hamel Husain** — How to Improve AI Agents With User Feedback (Video, 2026-12-11)

**来源｜Source**：https://www.youtube.com/watch?v=TSuL6Z4rEHU

**摘要｜TL;DR**
Langfuse 的 Lotte Verheyden 讲解如何利用用户信号——显式评分、行为信号、对话信号和结果信号——来优先审查轨迹并改进 AI 智能体，超越随机抽样或仅看负面反馈。 ｜ Lotte Verheyden from Langfuse explains how to use user signals—explicit ratings, behavioral, conversation, and outcome signals—to prioritize trace reviews and improve AI agents beyond random sampling or negative feedback alone.

**要点｜Takeaways**
• 在有足够数据后超越随机抽样；用户信号有助于优先审查哪些轨迹。 ｜ Move past random sampling once you have enough data; user signals help prioritize which traces to review.
• 仅看负面反馈会扭曲全貌；要结合多种信号类型。 ｜ Negative feedback alone distorts your picture; combine multiple signal types.
• 用户信号不是质量评分，而是用于错误分析和产品设计的线索。 ｜ User signals are not quality scores; they are cues for error analysis and product design.
• 设计产品，让用户在工作时自然留下行为、对话和结果信号。 ｜ Design your product so users naturally leave behavioral, conversation, and outcome signals.
• 智能体也能留下信号，从而自动分类意图、结果和问题。 ｜ Agents can leave signals too, enabling automated classification of intents, outcomes, and issues.

**启示｜Implication**
对于认真构建智能体系统的人来说，系统化的用户反馈是一个现实回路，让你的 AI 行为更可读、更可驾驭——这对于把 LLM 当作现实代码操纵者的人至关重要。 ｜ For serious builders of agentic systems, systematic user feedback is a reality-loop that makes your AI's behavior more legible and steerable—essential for anyone treating LLMs as reality-code manipulators.

**综合评分｜CompositeScore**
4.7

**主题｜Topics**
智能体 ｜ Agent
---


**标题｜Title**
📄 **Tianyi Yang, Chenjin Wang, Zexuan Wen, Tiangang Luo, Tianle Chen, Zihan Zhou, Jun Gao, Wenzheng Chen** — DriveVerse：面向生成、模拟与评估的智能体驾驶世界建模（论文，2026-12-10） ｜ 📄 **Tianyi Yang, Chenjin Wang, Zexuan Wen, Tiangang Luo, Tianle Chen, Zihan Zhou, Jun Gao, Wenzheng Chen** — DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation (Paper, 2026-12-10)

**来源｜Source**：https://arxiv.org/abs/2612.17071

**摘要｜TL;DR**
DriveVerse 引入了一种智能体驾驶世界模型，可自主构建安全关键场景并与驾驶策略进行闭环交互，通过新基准揭示了能力差距。 ｜ DriveVerse introduces an agentic driving world model that autonomously composes safety-critical scenarios and interacts closed-loop with driving policies, exposing capability gaps via a new benchmark.

**要点｜Takeaways**
• 将基于 VLM 的子智能体与交通执行层和多视角视频生成器结合为智能体世界模型。 ｜ Combines VLM-based subagents with a traffic execution layer and multi-view video generator into an agentic world model.
• 内部循环耦合事件组合、在线参与者控制、状态更新与合成；外部循环使用基于参考的可解性评估和记忆。 ｜ Inner loop couples event composition, actor control, state updates, and synthesis; outer loop uses solvability assessment and memory.
• 基于 90 个 Waymo 场景的基准和 720 次闭环回滚显示，驾驶策略的成功率仅为 20-50%。 ｜ Benchmark of 90 Waymo-grounded scenarios with 720 closed-loop rollouts shows driving policies succeed only 20-50%.
• 验证了有针对性的在线参与者控制和经验引导的场景细化。 ｜ Validates targeted online actor control and experience-guided scenario refinement.

**启示｜Implication**
智能体世界模型自主生成并模拟其自身场景，是朝着使用 LLM/VLM 智能体来操纵可计算现实的实质性一步，使模拟不再只是静态测试平台。 ｜ Agentic world models that generate and simulate their own scenarios are a concrete step toward using LLM/VLM agents to steer computable realities, making simulation more than a static testbed.

**综合评分｜CompositeScore**
4.0

**主题｜Topics**
智能体, 模拟 ｜ Agent, Simulation
---


**标题｜Title**
📄 **Jiaxing Yu, Dongyang Ren, Yishuo Xu, Xiaoyu Zhan, Dongjie Fu, Xiaohong Zhang, Yuanqi Li, Jie Guo, Yanwen Guo** — PersistentMem：面向长时程视频世界模型的持续3D记忆（论文，2026-12-10） ｜ 📄 **Jiaxing Yu, Dongyang Ren, Yishuo Xu, Xiaoyu Zhan, Dongjie Fu, Xiaohong Zhang, Yuanqi Li, Jie Guo, Yanwen Guo** — PersistentMem: Continual 3D Memory for Long-Horizon Video World Models (Paper, 2026-12-10)

**来源｜Source**：https://arxiv.org/abs/2612.16990

**摘要｜TL;DR**
PersistentMem 引入了一种持续 3D 记忆机制，通过对齐持久 RGB-D 记忆并构建 3D 几何，在长时程视频世界模型中保持空间一致性。 ｜ PersistentMem introduces a continual 3D memory mechanism that aligns persistent RGB-D memory and constructs 3D geometry to maintain spatial consistency in long-horizon video world models.

**要点｜Takeaways**
• PersistentMem 通过几何对齐维护持久 RGB-D 记忆，用于长时程视频生成。 ｜ PersistentMem maintains persistent RGB-D memory via geometric alignment for long-horizon video generation.
• 它构建 3D 几何以条件化后续帧，从而在长时间推演中提升空间一致性。 ｜ It constructs 3D geometry to condition subsequent frames, improving spatial consistency over extended rollouts.
• 一种训练策略将该记忆有效整合到长期视频生成中。 ｜ A training strategy effectively integrates the memory into long-term video generation.
• 实验表明，在长时间推演中，其空间一致性比现有方法更稳定。 ｜ Experiments show more stable spatial consistency than existing methods over extended rollouts.

**启示｜Implication**
实践哲学家应关注，因为改进持久世界模型是迈向更连贯模拟现实的一步，它同时支撑智能体规划与模拟假说探索。 ｜ A practitioner-philosopher should care because improving persistent world models is a step toward more coherent simulated realities, which underpins both agent planning and simulation hypothesis explorations.

**综合评分｜CompositeScore**
4.0

**主题｜Topics**
模拟 ｜ Simulation
