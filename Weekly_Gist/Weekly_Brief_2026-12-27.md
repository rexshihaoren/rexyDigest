# AI×Simulation｜每周雷达
## 智能体×世界模型｜本周严选：论文·视频·博文

> 整理者：Rex Ren

覆盖范围 Coverage window：**2026年12月20日 至 2026年12月27日** ｜ 入选 Items: **5**

### 核心看点 Overview（双语）
- 🏅 基于动作级先验校正的驾驶VLA自进化智能体验证 ｜ Self-Evolving Agentic Verification of Driving VLAs via Action-Level Prior Corrections
- 🏅 WorldShop：交互式世界模型的免训练场景编辑 ｜ WorldShop: Training-Free Scene Editing for Interactive World Models
- 🏅 OphENV：VLM 智能体是否有选择地依赖真实但不完美的眼科诊断工具？ ｜ OphENV: Do VLM Agents Selectively Rely on Real, Imperfect Ophthalmic Diagnostic Tools?

---


**标题｜Title**
📄 **Zhuo Deng, Zhicheng Du, Menghui Zhang, Lan Ma** — OphENV：VLM 智能体是否有选择地依赖真实但不完美的眼科诊断工具？（论文，2026-12-24） ｜ 📄 **Zhuo Deng, Zhicheng Du, Menghui Zhang, Lan Ma** — OphENV: Do VLM Agents Selectively Rely on Real, Imperfect Ophthalmic Diagnostic Tools? (Paper, 2026-12-24)

**来源｜Source**：https://arxiv.org/abs/2612.40861

**摘要｜TL;DR**
VLM 智能体未能有选择地依赖真实但不完美的诊断工具，工具访问没有带来可靠的准确率提升，因为它们很少从静默工具失败中恢复。 ｜ VLM agents fail to selectively rely on real but imperfect diagnostic tools, producing no reliable accuracy gain from tool access because they rarely recover from silent tool failures.

**要点｜Takeaways**
• 在九个 VLM 中，工具访问未带来可靠的准确率提升；正确输出有帮助，错误输出有损害，二者大致抵消。 ｜ Tool access brings no reliable accuracy gain across nine VLMs; correct outputs help and wrong outputs hurt roughly equally.
• 智能体在 56–79% 的病例中到达决定性工具，但只有 2–23% 能从静默失败中恢复。 ｜ Agents reach the decisive tool in 56–79% of cases but recover from silent failures in only 2–23%.
• 保证访问决定性工具并不能修复选择性依赖失败。 ｜ Guaranteeing access to the decisive tool does not repair the selective reliance failure.
• 端到端准确率掩盖了这种失败；评估必须分别测量到达、保留正确输出和从错误输出恢复。 ｜ End-to-end accuracy conceals this failure; evaluation must separately measure reaching, keeping correct outputs, and recovering from wrong outputs.
• 静默工具失败是现实存在的，挑战了成功工具调用提供可靠证据的假设。 ｜ Silent tool failures are realistic and challenge the assumption that a successful tool call provides reliable evidence.

**启示｜Implication**
实践者-哲学家应关注：这表明工具增强的智能体尚不能有选择地信任不完美的现实信号，这对任何认为它们能通过工具安全操纵现实的假设提出了挑战。 ｜ A practitioner-philosopher should care because this exposes a fundamental fragility in tool-using agents: they cannot yet selectively trust imperfect real-world signals, which challenges any assumption that they can safely manipulate reality through tools.

**综合评分｜CompositeScore**
4.8

**主题｜Topics**
智能体 ｜ Agent
---


**标题｜Title**
📝 **Latent.Space** — 人工代码审查的消亡？—— Greptile CEO Daksh Gupta（博客，2026-12-24） ｜ 📝 **Latent.Space** — The Death of Human Code Review? — Greptile CEO Daksh Gupta (Blog, 2026-12-24)

**来源｜Source**：https://latent.space/p/greptile/

**摘要｜TL;DR**
Greptile CEO Daksh Gupta 讨论客户如何将 API 变成自主代码审查机器人，并让这些机器人回接到编码智能体形成循环，以及 v6 如何在精度、召回和成本之间取得平衡。 ｜ Greptile CEO Daksh Gupta discusses how customers turned the API into autonomous code review bots that now loop back into coding agents, and how v6 balances precision, recall, and cost for AI code review.

**要点｜Takeaways**
• 审查机器人最初是客户用 Greptile API 自行构建的项目，随后客户将审查器接回编码智能体，形成自主循环。 ｜ Review bots started as customer projects using Greptile’s API before the company productized them; customers then connected the reviewer back to coding agents, creating an autonomous loop.
• 对于智能体审查者，精度比人类审查更重要，因为智能体可能会按吹毛求疵的意见改写原本可用的代码。 ｜ For agent reviewers, precision matters more than for humans because agents may dutifully rewrite working code on nitpicks.
• Greptile v6 在其 Validation Bench 上报告，1 美元的 Base 审查能捕获 69.8% 的严重和关键 bug，反映成本与推理的权衡。 ｜ Greptile v6 on its Validation Bench reports the $1 Base review catches 69.8% of severe and critical bugs, reflecting cost/reasoning tradeoffs.
• 需要第二个智能体独立审查才能发现第一个智能体的错误；自动合并由客户先于 Greptile 启用，涉及账单相关改动时更谨慎。 ｜ Independent second-agent review is needed to catch mistakes the first agent made; auto-merge was enabled by customers before Greptile allowed it, with caution around billing changes.

**启示｜Implication**
这表明自主智能体不只是助手，而是活跃的代码审查者和提交者，将软件开发变成自我参照的循环，实践者-哲学家应视其为 AI 操纵可执行现实（代码）的微观案例。 ｜ This shows autonomous agents are not just assistants but active code reviewers and committers, turning software development into a self-referential loop that practitioner-philosophers should study as a microcosm of AI manipulating executable reality.

**综合评分｜CompositeScore**
4.7

**主题｜Topics**
智能体 ｜ Agent
---


**标题｜Title**
📄 **Hyemin Boo, Yeongeun Byeon, Jiyoung Lee** — 用于多模态工具使用智能体的校准拒绝优化（论文，2026-12-24） ｜ 📄 **Hyemin Boo, Yeongeun Byeon, Jiyoung Lee** — Calibrated Refusal Optimization for Multimodal Tool-Use Agents (Paper, 2026-12-24)

**来源｜Source**：https://arxiv.org/abs/2612.40753

**摘要｜TL;DR**
本文识别了多模态工具使用智能体中的“拒绝崩溃”现象——微调会降低其识别不可回答问题能力——并引入Rotus，一种带有拒绝、推理和工具使用奖励的校准阶段，可恢复可靠的拒绝行为和准确性。 ｜ This paper identifies 'refusal collapse' in multimodal tool-use agents—where fine-tuning degrades their ability to recognize unanswerable questions—and introduces Rotus, a calibration stage with refusal, reason, and tool-use rewards that restores reliable refusal behavior and accuracy.

**要点｜Takeaways**
• 智能体微调可能导致“拒绝崩溃”，急剧削弱多模态工具使用智能体拒绝不可回答查询的能力。 ｜ Agentic fine-tuning can cause 'refusal collapse,' sharply degrading multimodal tool-use agents' ability to reject unanswerable queries.
• Rotus是一个后训练校准阶段，对有效拒绝进行联合信用分配，并惩罚相对于最短成功工具调用轨迹的额外步骤。 ｜ Rotus is a post-training calibration stage that jointly credits valid refusals and penalizes extra tool-use steps relative to the shortest successful rollout.
• 作者构建了HARD和HARD-X基准，专门用于在工具需求设置中训练和评估拒绝行为。 ｜ The authors build HARD and HARD-X benchmarks specifically to train and evaluate refusal behavior in tool-demanding settings.
• Rotus在HARD-X、MoHoBench、VizWiz、POPE和MM-SafetyBench上零样本地提升了拒绝可靠性和可回答问题的准确性。 ｜ Rotus improves refusal reliability and accuracy on answerable questions zero-shot across HARD-X, MoHoBench, VizWiz, POPE, and MM-SafetyBench.
• 该方法适用于CoF、DeepEyesV2和Metis等现有智能体。 ｜ The method applies to existing agents including CoF, DeepEyesV2, and Metis.

**启示｜Implication**
对于操控自主智能体的实践者而言，这揭示了一个关键失效模式——优化工具使用可能会抹去认知谦逊——并提供了一个具体的方案来构建知道何时说“不知道”的智能体。 ｜ For practitioners steering autonomous agents, this exposes a critical failure mode—optimizing for tool use can erase epistemic humility—and offers a concrete recipe to build agents that know when they don't know.

**综合评分｜CompositeScore**
4.7

**主题｜Topics**
智能体 ｜ Agent
---


**标题｜Title**
📄 **Jiho Choi, Vijay Kumar BG, Sparsh Garg, Hyunjung Shim, Manmohan Chandraker, Abhishek Aich** — 基于动作级先验校正的驾驶VLA自进化智能体验证（论文，2026-12-24） ｜ 📄 **Jiho Choi, Vijay Kumar BG, Sparsh Garg, Hyunjung Shim, Manmohan Chandraker, Abhishek Aich** — Self-Evolving Agentic Verification of Driving VLAs via Action-Level Prior Corrections (Paper, 2026-12-24)

**来源｜Source**：https://arxiv.org/abs/2612.41273

**摘要｜TL;DR**
TestDrive是一个自进化验证智能体，通过从观测驾驶结果中学习动作级先验校正，跨会话改进驾驶VLA策略的预算闭环验证。 ｜ TestDrive is a self-evolving verification agent that learns action-level prior corrections from observed driving outcomes to improve budgeted closed-loop verification of driving VLA policies across sessions.

**要点｜Takeaways**
• TestDrive使用语言模型诱导的先验，并根据观测结果在动作级别进行校正，而不是直接迁移失败率。 ｜ TestDrive uses an LLM-elicited prior and corrects it at the action level based on observed outcomes, rather than transferring failure rates directly.
• 在144次仿真请求的单会话验证中，TestDrive在两个基准和两个驾驶VLA策略上比最强基线提高了2.6–6.2个百分点。 ｜ In single-session verification with 144 simulation requests, TestDrive improves accuracy by 2.6–6.2 percentage points over the strongest baseline on two benchmarks and two driving VLA policies.
• 在持续验证中，与没有校正记忆的变体相比，学习到的校正使新条件下的初始准确率对SimLingo提高9.2个百分点，对ORION提高16.8个百分点。 ｜ In continual verification, learned corrections boost initial accuracy on new conditions by 9.2 percentage points for SimLingo and 16.8 for ORION compared with no correction memory.
• 引入了B2D-VerQA-192和CVC-VerQA-50问答基准，其策略特定参考答案来自独立的闭环仿真。 ｜ Introduces B2D-VerQA-192 and CVC-VerQA-50 QA benchmarks with policy-specific reference answers derived from independent closed-loop simulations.
• 该智能体选择信息量大的实验，并将结果与先验结合，以在每个会话中回答行为问题。 ｜ The agent selects informative experiments and integrates outcomes with priors to answer behavioral questions within each session.

**启示｜Implication**
对于构建自主验证循环的实践者而言，TestDrive证明学习对语言模型先验的组合式校正——而非原始统计量——可以使基于仿真的预算测试跨条件更准确且可复用，这是朝着自我改进的智能体监督迈出的具体一步。 ｜ For practitioners building autonomous verification loops, TestDrive demonstrates that learning compositional corrections to LLM priors—rather than raw statistics—can make budgeted simulation-based testing more accurate and reusable across conditions, a concrete step toward self-improving agent oversight.

**综合评分｜CompositeScore**
4.5

**主题｜Topics**
智能体, 模拟 ｜ Agent, Simulation
---


**标题｜Title**
📄 **Kiymet Akdemir, Yusuf Dalva, Pinar Yanardag** — WorldShop：交互式世界模型的免训练场景编辑（论文，2026-12-24） ｜ 📄 **Kiymet Akdemir, Yusuf Dalva, Pinar Yanardag** — WorldShop: Training-Free Scene Editing for Interactive World Models (Paper, 2026-12-24)

**来源｜Source**：https://arxiv.org/abs/2612.41455

**摘要｜TL;DR**
WorldShop 是一个免训练框架，通过将模型上下文记忆作为编辑界面，把重叠观察投影到全景图、应用编辑并同步潜在历史，实现对自回归世界模型的持续滚动内编辑。 ｜ WorldShop is a training-free framework that enables persistent in-rollout editing of autoregressive world models by treating the model's context memory as an editing interface, projecting observations into a panorama, applying edits, and syncing changes across latent history.

**要点｜Takeaways**
• WorldShop 支持在交互探索过程中对已生成的世界内容进行免训练且持久的编辑。 ｜ WorldShop enables training-free, persistent editing of generated world content during interactive exploration.
• 它将重叠的记忆观察投影到统一全景图，应用编辑，并在存储的潜在历史中同步更改。 ｜ It projects overlapping memory observations into a unified panorama, applies the edit, and synchronizes changes across stored latent history.
• 编辑通过模型现有的自回归检索机制在相机运动和再次访问时保持持久。 ｜ Edits persist across camera motion and revisits via the model's existing autoregressive retrieval mechanism.
• 支持以文本或参考图像引导的对象替换、插入、移除和重新风格化。 ｜ Supports object replacement, insertion, removal, and restyling guided by text or reference images.
• 实验显示 97.0% 局部和 99.0% 全局编辑成功率，远超最强基线。 ｜ Achieves 97.0% local and 99.0% global edit success, vastly outperforming the strongest baseline.

**启示｜Implication**
对实践哲学家而言，WorldShop 表明可以通过直接重写构成世界状态的潜在记忆来实现对模拟世界的持久修改，凸显了模拟现实的可计算性与可操纵性。 ｜ For a practitioner-philosopher, WorldShop demonstrates that persistent modification of simulated worlds can be achieved by directly rewriting the latent memory that constitutes the world's state, underscoring the computability and manipulability of simulated realities.

**综合评分｜CompositeScore**
4.2

**主题｜Topics**
模拟 ｜ Simulation
