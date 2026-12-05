# AI×Simulation｜每周雷达
## 智能体×世界模型｜本周严选：论文·视频·博文

> 整理者：Rex Ren

覆盖范围 Coverage window：**2026年11月29日 至 2026年12月06日** ｜ 入选 Items: **5**

### 核心看点 Overview（双语）
- 🏅 Engine Goals：按你的优先级改进智能体 ｜ Engine Goals: Improve Agents Based on Your Priorities
- 🏅 上下文检索：智能体的记忆 / LangChain Academy ｜ Context Retrieval: Memory for Agents / LangChain Academy
- 🏅 面向智能体的上下文检索与记忆 ｜ Context Retrieval and Memory for Agents

---


**标题｜Title**
📺 **LangChain** — Engine Goals：按你的优先级改进智能体（视频，2026-12-03） ｜ 📺 **LangChain** — Engine Goals: Improve Agents Based on Your Priorities (Video, 2026-12-03)

**来源｜Source**：https://www.youtube.com/watch?v=jQdwBmKmsqo

**摘要｜TL;DR**
LangChain 推出 Engine Goals 功能，可让你指定期望的智能体结果，LangSmith Engine 据此自动调查轨迹并推荐针对性改进。 ｜ LangChain introduces Engine Goals, a feature that lets you specify desired agent outcomes, which LangSmith Engine uses to automatically investigate traces and recommend targeted improvements.

**要点｜Takeaways**
• Engine Goals 将“让邮件更好”之类的定性目标转化为可追踪指标（例如无需编辑即发送的邮件占比）。 ｜ Engine Goals turns qualitative goals like "make emails better" into trackable metrics (e.g., share of emails sent without edits).
• Engine 自动比较成功与失败的运行，找出根本原因并推荐指令修改。 ｜ Engine automatically compares successful vs. unsuccessful runs to identify root causes and recommend instruction changes.
• 推荐的修复经审核后即可部署，形成持续改进循环。 ｜ Recommended fixes are ready to deploy after review, enabling a continuous improvement loop.
• 该功能处于公开测试阶段，2026 年底前对新 LangSmith Plus 用户免费。 ｜ The feature is in public beta and free for new LangSmith Plus users through 2026.

**启示｜Implication**
对实践型哲学家而言，目标导向的智能体改进将“通过将意图编码为可执行指标来引导自主系统”这一理念操作化，向能在可计算现实中自我纠正的智能体迈进。 ｜ For practitioner-philosophers, goal-oriented agent improvement operationalizes the idea of steering autonomous systems by encoding intentions into executable metrics, moving closer to agents that self-correct within a computable reality.

**综合评分｜CompositeScore**
4.7

**主题｜Topics**
智能体 ｜ Agent
---


**标题｜Title**
📺 **LangChain** — 上下文检索：智能体的记忆 / LangChain Academy（视频，2026-12-03） ｜ 📺 **LangChain** — Context Retrieval: Memory for Agents / LangChain Academy (Video, 2026-12-03)

**来源｜Source**：https://www.youtube.com/watch?v=_ruf0tHfOMo

**摘要｜TL;DR**
这个来自LangChain Academy的视频课程讲解智能体如何检索上下文和记忆，指出三个常见的检索失败点，并介绍Deep Agents框架如何解决这些问题。 ｜ This video lesson from LangChain Academy explains how agents retrieve context and memory, identifies three common retrieval failure points, and shows how the Deep Agents harness addresses them.

**要点｜Takeaways**
• 智能体必须像开卷考试的学生一样搜索私有或近期信息。 ｜ Agents must search for private or recent information like a student in an open-book exam.
• 视频详细拆解了智能体记忆检索中三个常见的失败环节。 ｜ The video breaks down three common failure points in agent memory retrieval.
• Deep Agents是LangChain的开源智能体框架，旨在修复每个检索失败点。 ｜ Deep Agents is LangChain's open-source agent harness designed to fix each retrieval failure.
• 完整课程可在LangChain Academy的Deep Agents课程中免费学习。 ｜ The full lesson is available for free in LangChain Academy's Deep Agents course.

**启示｜Implication**
构建自主智能体的实践者需要稳健的上下文检索来避免记忆错误，因此本课程对操控工具型LLM具有直接实用价值。 ｜ Practitioners building autonomous agents need robust context retrieval to avoid memory errors, making this lesson directly useful for steering tool-using LLMs.

**综合评分｜CompositeScore**
4.7

**主题｜Topics**
智能体 ｜ Agent
---


**标题｜Title**
📺 **LangChain** — 面向智能体的上下文检索与记忆（视频，2026-12-01） ｜ 📺 **LangChain** — Context Retrieval and Memory for Agents (Video, 2026-12-01)

**来源｜Source**：https://www.youtube.com/watch?v=lpfenT47boI

**摘要｜TL;DR**
LangChain 视频讲解智能体如何高效检索上下文并通过搜索工具、分页读取、文件卸载、子智能体过滤和提示注入意识来避免上下文过载。 ｜ A LangChain video explaining how agents retrieve context efficiently and avoid context overload by using search tools, paged reading, file offloading, subagent filtering, and prompt-injection awareness in Deep Agents.

**要点｜Takeaways**
• 智能体必须检索私有或最新信息，因为上下文窗口无法容纳全部内容。 ｜ Agents must retrieve private/recent information because context windows can't hold everything.
• 使用 glob/grep 精确搜索，向量存储做语义搜索；大文件按页读取。 ｜ Use glob/grep for exact search and vector stores for semantic search; read large files a page at a time.
• 将超过约 2 万 token 的工具结果卸载到文件并返回文件路径，以保留上下文。 ｜ Offload large tool results (over ~20k tokens) to files and return file paths to preserve context.
• 用子智能体过滤错误检索结果；防范提示注入和过期数据。 ｜ Filter wrong retrieval results with subagents; guard against prompt injection and stale data.
• Deep Agents 在开源智能体框架中实现了这些模式。 ｜ Deep Agents implements these patterns in an open-source agent harness.

**启示｜Implication**
这对实践者-哲学家很重要，因为它将‘上下文有限’这一抽象约束转化为具体机制，从而操控智能体的认知，这也是通过 LLM 操纵现实代码的实操一面。 ｜ It matters because it turns the abstract 'context is limited' constraint into concrete mechanisms for steering what an agent knows, which is the practical side of manipulating reality-code through LLMs.

**综合评分｜CompositeScore**
4.7

**主题｜Topics**
智能体 ｜ Agent
---


**标题｜Title**
📺 **LangChain** — LangChain Academy 新课程：通过评估改进智能体（视频，2026-12-03） ｜ 📺 **LangChain** — LangChain Academy New Course: Improving Agents with Evals (Video, 2026-12-03)

**来源｜Source**：https://www.youtube.com/watch?v=vajWLt7JWyc

**摘要｜TL;DR**
LangChain 的新课程教授如何为 AI 智能体构建系统性评估，涵盖确定性评估器和 LLM 作为评判者、离线与在线评估，以及在隔离环境中进行基准评分。 ｜ LangChain's new course teaches how to build systematic evaluations for AI agents, covering deterministic and LLM-as-judge evaluators, offline and online evals, and benchmark scoring in isolated environments.

**要点｜Takeaways**
• 传统软件测试对智能体失效，因为输出在多次运行中会变化，且正确答案可能来自有缺陷的工具调用序列。 ｜ Traditional software tests fail for agents because outputs vary across runs and correct answers can arise from flawed tool-call sequences.
• 从评估核心组件开始，然后使用基于代码的评估器进行确定性检查，用 LLM 作为评判者处理定性方面。 ｜ Start with core eval components, then use code-based evaluators for deterministic checks and LLM-as-judge for qualitative aspects.
• 离线评估在部署前测试变更，而在线评估监控智能体面对真实用户时的行为。 ｜ Offline evals test changes before deployment, while online evals monitor agent behavior against real users.
• 使用 Harbor 等框架进行基准测试，对智能体在隔离环境中留下的最终状态评分。 ｜ Benchmarks with frameworks like Harbor score the end state agents leave in isolated environments.
• 系统化的评估框架让你能够衡量智能体是否随时间改进。 ｜ A systematic eval framework lets you measure whether your agent is improving over time.

**启示｜Implication**
实践哲学家应该关心，因为严格的评估是可靠地引导自主智能体的基础——将它们从不透明的神谕转变为可测量、可调试的工具，从而可以有意改进，这对于智能体成为现实代码的有意操纵者至关重要。 ｜ A practitioner-philosopher should care because rigorous evaluation is the foundation for steering autonomous agents reliably—transforming them from opaque oracles into measurable, debuggable tools that can be deliberately improved, which is essential if agents are to become intentional manipulators of reality-code.

**综合评分｜CompositeScore**
4.7

**主题｜Topics**
智能体 ｜ Agent
---


**标题｜Title**
📺 **LangChain** — 如何构建和部署托管智能体 / 第1课 / LangChain 学院（视频，2026-11-30） ｜ 📺 **LangChain** — How to Build and Deploy with Managed Agents / Lesson 1 / LangChain Academy (Video, 2026-11-30)

**来源｜Source**：https://www.youtube.com/watch?v=BZt_s9OpsB0

**摘要｜TL;DR**
LangChain 学院课程介绍托管深度智能体，将生产智能体分为业务逻辑、代理框架和运行时三部分，并用一条命令部署到 LangSmith，提供持久化运行。 ｜ LangChain Academy lesson introduces Managed Deep Agents, which splits production agents into business logic, agent harness, and runtime, and deploys to LangSmith with durable runs via one command.

**要点｜Takeaways**
• 生产智能体由三部分组成：你的业务逻辑、代理框架和运行时。 ｜ Production agents have three parts: your business logic, the agent harness, and the runtime.
• 托管深度智能体提供框架和运行时，你只需编写指令和工具。 ｜ Managed Deep Agents supplies the harness and runtime, leaving you to write instructions and tools.
• 一条命令即可部署到 LangSmith，并获得持久化运行，任务中途崩溃也不丢失工作。 ｜ One command deploys to LangSmith with durable runs, so crashes mid-task don't lose work.
• 课程重点是你构建什么与哪些部分由托管服务提供。 ｜ The course focuses on what you build vs. what is managed for you.

**启示｜Implication**
实践者-哲学家应关注，因为它澄清了你必须编写的最小“现实代码”与执行并持久化自主智能体的托管基底之间的区别。 ｜ A practitioner-philosopher should care because it clarifies the minimal 'reality-code' you must author versus the managed substrate that executes and persists autonomous agents.

**综合评分｜CompositeScore**
4.7

**主题｜Topics**
智能体 ｜ Agent
