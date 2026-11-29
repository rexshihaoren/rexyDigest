# AI×Simulation｜每周雷达
## 智能体×世界模型｜本周严选：论文·视频·博文

> 整理者：Rex Ren

覆盖范围 Coverage window：**2026年11月22日 至 2026年11月29日** ｜ 入选 Items: **5**

### 核心看点 Overview（双语）
- 🏅 当我们能读取世界模型时，还需要强化学习吗？ ｜ Do We Still Need Reinforcement Learning When We Can Read the World Model?
- 🏅 Deep Agents 教程：通过密室逃脱游戏边玩边学 ｜ Deep Agents Tutorial: Learn It by Playing an Escape Room
- 🏅 Clay 如何构建 GTM 智能体 —— Jeff Barg，AI 负责人 ｜ How Clay Builds GTM Agents — Jeff Barg, Head of AI

---


**标题｜Title**
📺 **LangChain** — Deep Agents 教程：通过密室逃脱游戏边玩边学（视频，2026-11-25） ｜ 📺 **LangChain** — Deep Agents Tutorial: Learn It by Playing an Escape Room (Video, 2026-11-25)

**来源｜Source**：https://www.youtube.com/watch?v=PY5d-_fycso

**摘要｜TL;DR**
LangChain 的教程通过密室逃脱游戏教授 Deep Agents，涵盖文件系统工具、上下文管理、记忆、人机回环、沙箱和追踪。 ｜ LangChain's tutorial uses an escape room game to teach Deep Agents, covering file system tools, context management, memory, human-in-the-loop, sandboxes, and tracing.

**要点｜Takeaways**
• Deep Agents 是 LangChain 的开源智能体框架，使用文件系统工具和草稿空间。 ｜ Deep Agents is LangChain's open-source agent harness that uses file system tools and scratch space.
• 密室逃脱将智能体概念映射到游戏：grep 保持上下文清晰，ls 查找隐藏文件，断电开启新线程。 ｜ The escape room maps agent concepts to gameplay: grep keeps context clear, ls finds hidden files, and a power cut starts a new thread.
• 在执行有风险动作或不可信代码前，人机回环和沙箱必不可少。 ｜ Human-in-the-loop and sandboxes are essential before risky actions or untrusted code.
• 长期记忆与 LangSmith 追踪支持跨线程持久化和调试。 ｜ Long-term memory and LangSmith tracing enable persistence and debugging across threads.
• 教程附有 Deep Agents 文档和 LangChain Academy 课程链接，可动手学习。 ｜ The tutorial links to Deep Agents docs and the LangChain Academy course for hands-on learning.

**启示｜Implication**
实践者-哲学家应关注，因为掌握 Deep Agents 等具体智能体脚手架是驾驭可能操纵模拟环境“现实代码”的自主系统的前提。 ｜ A practitioner-philosopher should care because mastering concrete agent scaffolding like Deep Agents is prerequisite to steering autonomous systems that may manipulate the reality-code of simulated environments.

**综合评分｜CompositeScore**
4.8

**主题｜Topics**
智能体 ｜ Agent
---


**标题｜Title**
📝 **Basil Chatha** — Clay 如何构建 GTM 智能体 —— Jeff Barg，AI 负责人（博客，2026-11-26） ｜ 📝 **Basil Chatha** — How Clay Builds GTM Agents — Jeff Barg, Head of AI (Blog, 2026-11-26)

**来源｜Source**：https://latent.space/p/how-clay-builds-gtm-agents-jeff-barg-head-of-ai/

**摘要｜TL;DR**
Clay 的 AI 负责人分享了构建智能体基础设施的实战经验：编码智能体擅长 Bash/Python，过早后训练是错误，自动模型路由优于让客户选择，而智能体仍无法从长轨迹中调试其他智能体。 ｜ Clay's Head of AI shares hard-won lessons on building agent infrastructure: coding agents excel at Bash/Python, premature post-training is a mistake, automatic model routing beats customer choice, and agents still cannot debug agents from long traces.

**要点｜Takeaways**
• 编码智能体擅长 Bash 和 Python；过于受限的工具让 Sculptor 在真实任务（如预订会议）上失败。 ｜ Coding agents are strong at Bash and Python; overly restrictive tools made Sculptor fail at real tasks like booking meetings.
• 在年度推理支出达到 1 千万至 1 亿美元之前不要后训练；先换用更便宜的开源权重模型。 ｜ Don't post-train until annual inference spend hits $10M–$100M; first swap in cheaper open-weight models.
• 客户讨厌选择模型；Clay 即将推出按任务自动路由，同时为高级用户保留手动控制。 ｜ Customers hate picking models; Clay is launching an automatic per-task router while keeping manual control for power users.
• Clay 在 BullMQ + Postgres/ClickHouse 上运行智能体，不使用 Temporal/LangGraph，并增加节流和暂停/恢复以应对规模峰值。 ｜ Clay runs agents on BullMQ + Postgres/ClickHouse without Temporal/LangGraph, adding throttling and pause/resume for scale spikes.
• 智能体仍无法从长轨迹中调试其他智能体——它们会标记耗时步骤而不是根本原因。 ｜ Agents still can't debug other agents from long traces—they flag slow steps rather than root causes.

**启示｜Implication**
这份实战报告揭示了自主智能体当前的失败模式以及如何驾驭它们，对于将 AI 与市场视为现实代码操纵者的人来说至关重要。 ｜ This field report reveals the current failure modes of autonomous agents and how to steer them, which is essential for anyone treating AI plus markets as reality-code manipulators.

**综合评分｜CompositeScore**
4.8

**主题｜Topics**
智能体 ｜ Agent
---


**标题｜Title**
📄 **Mingchao Zhang, Miduo Cui, Kangze He, Yuanjun Li, Dapeng Li, Ce Zhang, Chuanchen Luo, Xue Yan, Mingzhe Xing, Zhumin Chen, Hangyu Mao, Bin Zhang, Zhiwei Xu** — 当我们能读取世界模型时，还需要强化学习吗？（论文，2026-11-25） ｜ 📄 **Mingchao Zhang, Miduo Cui, Kangze He, Yuanjun Li, Dapeng Li, Ce Zhang, Chuanchen Luo, Xue Yan, Mingzhe Xing, Zhumin Chen, Hangyu Mao, Bin Zhang, Zhiwei Xu** — Do We Still Need Reinforcement Learning When We Can Read the World Model? (Paper, 2026-11-25)

**来源｜Source**：https://arxiv.org/abs/2611.34656

**摘要｜TL;DR**
基于LLM的编码智能体可以直接从可读的环境源代码合成控制策略，在少得多的经验下匹配或超越传统强化学习。 ｜ LLM-based coding agents can directly synthesize control policies from readable environment source code, matching or outperforming conventional reinforcement learning with substantially less experience.

**要点｜Takeaways**
• 自主LLM编码智能体将环境源代码转化为可执行决策规则，无需任务特定的强化学习训练。 ｜ Autonomous LLM coding agents translate environment source code into executable decision rules without task-specific RL training.
• 在多种基准测试中，合成策略匹配或超越传统强化学习，且所需交互经验大幅减少。 ｜ Synthesized policies match or outperform conventional RL across diverse benchmarks while requiring far less interaction experience.
• 基于反馈的迭代优化产生可解释的决策规则，并随反馈不断演化。 ｜ Feedback-driven refinement produces interpretable decision rules that evolve over time.
• 源代码访问至关重要；没有源代码生成的策略表现较差，凸显可读世界模型的价值。 ｜ Access to source code is critical; policies generated without it perform worse, highlighting the value of readable world models.

**启示｜Implication**
这项工作表明，操控智能体可能转变为阅读和编辑世界模型/代码，而非昂贵的试错，强化了环境可计算且可直接操纵的观点。 ｜ This work suggests that steering agents may become a matter of reading and editing the world model/code rather than costly trial-and-error, reinforcing a view of environments as computable and directly manipulable.

**综合评分｜CompositeScore**
4.8

**主题｜Topics**
智能体 ｜ Agent
---


**标题｜Title**
📺 **LangChain** — 我们开源了我们的设计大脑（视频，2026-11-23） ｜ 📺 **LangChain** — We Open Sourced Our Design Brain (Video, 2026-11-23)

**来源｜Source**：https://www.youtube.com/watch?v=emId9_O2sU8

**摘要｜TL;DR**
LangChain 开源了 Content Studio，一个基于 Deep Agents 的 Slack 设计智能体，能生成可编辑的 HTML 图形和动画时间线，并三步部署。 ｜ LangChain open-sourced Content Studio, a Slack design agent built on Deep Agents that generates editable HTML graphics and animation timelines and deploys in three steps.

**要点｜Takeaways**
• Content Studio 现已开源，已生成 3000 多个资产，所有图形都是 HTML 页面、视频都是动画时间线，保持可编辑和符合品牌。 ｜ Content Studio is now open source and has generated over 3,000 assets, with every graphic an HTML page and every video an animation timeline, keeping work editable and on-brand.
• 它基于 Deep Agents 构建，每个 Slack 线程都有沙箱，并可通过 Managed Deep Agents 三步部署。 ｜ It runs on Deep Agents with memory and a sandbox for every Slack thread, and can be deployed via Managed Deep Agents in three steps.
• 它能把 Paper 中的故事板制作成 30 秒发布视频，并在过程中吸收线程中的反馈。 ｜ It can take a storyboard from Paper to a final 30-second launch film, incorporating feedback from the thread along the way.
• Fork 仓库并添加技能来定制你自己的设计智能体。 ｜ Fork the repo and add skills to customize your own design agent.

**启示｜Implication**
从业者可以用这个开源参考来部署具有记忆、沙箱和工具使用的生产级多模态自主智能体；品牌知识被编码为智能体记忆并持续约束生成，也展示了“现实即代码”的微观操控。 ｜ Practitioners get a concrete open-source reference for deploying production multi-modal autonomous agents with memory, sandboxing, and tool use, while brand knowledge encoded as agent memory shows a microcosm of steering reality as code.

**综合评分｜CompositeScore**
4.7

**主题｜Topics**
智能体 ｜ Agent
---


**标题｜Title**
📺 **LangChain** — LangChain GTM 智能体内部：一个智能体，47 个用例（视频，2026-11-24） ｜ 📺 **LangChain** — Inside LangChain’s GTM agent: one agent, 47 use cases (Video, 2026-11-24)

**来源｜Source**：https://www.youtube.com/watch?v=ID6SE3eY3PY

**摘要｜TL;DR**
LangChain 基于 Deep Agents 构建的 GTM 智能体将 47 个用例整合到一个集中路由系统中，使用 LangSmith Engine 优化成本，每周以每次 170 美元的成本促成约 46 次会议。 ｜ LangChain's GTM agent built on Deep Agents consolidates 47 use cases into one centrally routed system, uses LangSmith Engine for cost optimization, and drives 46 meetings per week at $170 each.

**要点｜Takeaways**
• 从单一的 SDR 邮件起草工具演变为拥有 47 张图的中央智能体，每周公司半数员工使用。 ｜ Evolved from a single SDR email drafter to one central agent with 47 graphs, used by half the company weekly.
• 请求在到达执行框架之前按角色路由，并配有专用智能体界面以支持多样化的 GTM 任务。 ｜ Requests are routed by role before reaching the harness, with a dedicated agent UI to support diverse GTM tasks.
• LangSmith Engine 发现了一个改动，使联系人丰富流程成本降低约 40%。 ｜ LangSmith Engine identified a change that cut contact enrichment costs by about 40%.
• 该智能体每周促成约 46 次会议，每次成本 170 美元，草拟回复不到 3 分钟即可发出，而人工需要 5.5 小时。 ｜ The agent drives about 46 meetings per week at $170 per meeting, with drafted replies sent in under 3 minutes versus 5.5 hours manually.
• 建议：从狭窄用例开始，建立专门的 GTM 工程团队，并将品牌声音编码为可复用技能。 ｜ Advice: start with a narrow use case, build a dedicated GTM engineering team, and encode brand voice into reusable skills.

**启示｜Implication**
这个生产案例展示了自主智能体如何像市场工具一样被引导和优化，使“商业现实是可调试和可操纵的代码”这一想法变得具体。 ｜ This production case shows how autonomous agents can be steered and optimized like market instruments, making tangible the idea that business reality is code that can be debugged and manipulated.

**综合评分｜CompositeScore**
4.7

**主题｜Topics**
智能体 ｜ Agent
