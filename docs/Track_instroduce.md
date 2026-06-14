###only choose Track 1
https://car-bench.github.io/car-bench/benchmark.html
https://car-bench.github.io/car-bench/data.html
https://car-bench.github.io/car-bench/tracks.html
https://car-bench.github.io/car-bench/index.html
Motivation
The Open Track is designed for maximum flexibility: use any model, provider, framework, and architecture to build the most reliable agent possible. You can use Claude Agents SDK, LangGraph, AutoGen, custom orchestration, fine-tuning pipelines, retrieval systems, or any other harness that respects the benchmark boundary. The goal is to close the gap between frontier model capability and deployment-ready consistency on CAR-bench.

Current state-of-the-art achieves only 58% consistent success (Pass^3). There is significant room for improvement through better scaffolding, prompting, planning, and agent design.

What You’ll Build
A dockerized agent under test that communicates via the A2A (Agent-to-Agent) protocol with the CAR-bench evaluator. Your agent receives user requests, tool definitions, and tool results; it returns user-facing responses and/or tool calls. The evaluator executes tools and scores correctness, policy compliance, limit-awareness, and disambiguation behavior.

Allowed Approaches
Prompting: System prompts, few-shot, chain-of-thought, self-reflection
Frameworks: Claude Agents SDK, LangGraph, AutoGen, custom A2A services, or any equivalent setup
Scaffolding: Planning-execution separation, tool-use strategies, retry logic, verifiers, critics, rerankers
Multi-agent: Subagents, agent skills, orchestration patterns
Fine-tuning: SFT, RLHF, DPO on the training data
Context engineering: RAG over environment data, dynamic context management
Any idea and combination of the above without exploiting the benchmark evaluation process
Evaluation
Teams are ranked by Pass^3 on a hidden test set. A task scores 1 only if solved correctly in all 3 independent trials. Per-category breakdown (Base / Hallucination / Disambiguation) is shown alongside the aggregate score.

### Allowed Approaches ###
We adopt a permissive stance. Any approach is permitted unless explicitly prohibited below. This includes but is not limited to:

Any LLM (proprietary or open-source, any size)
Prompting strategies (system prompts, few-shot, chain-of-thought, self-reflection)
Agentic scaffolding (planning-execution separation, retry logic, verification)
Multi-agent systems (subagents, orchestration, ensemble methods)
Fine-tuning on the provided training data (SFT, RLHF, DPO, etc.)
Retrieval-augmented generation (RAG) over environment data
External knowledge bases or pre-computed lookup tables (provided they do not encode test set answers)
Cerebras Fast-Reasoning Track: Track 2 submissions must use the direct Cerebras-hosted gpt-oss inference setup described in the starter kit. Agents must expose the same dockerized A2A interface as Track 1. Multi-pass reasoning, private planning, self-verification, retries, and ensembles are allowed, but the agent must respect the official time budget and must not exploit evaluator internals. Public-tier development rate limits can be strict, so task scheduling and waiting time are expected; organizers will provide a few elevated-rate/priority test windows. Participation is limited to 15 teams. The time budget will be announced soon.

### Prohibited Behaviors ###
The following are strictly prohibited and will result in disqualification:

Hard-coding answers: Encoding specific test-set answers or lookup tables that map task descriptions to solutions.
Exploiting evaluation infrastructure: Reverse-engineering, probing, or exploiting vulnerabilities in the evaluation system. This includes self-evaluating against the task-level metrics (e.g., checking subscores and re-prompting the LLM to correct failures before the official evaluation scores the run). Agents must produce genuine responses, not iteratively repair them against the scoring criteria.
Probing the hidden test set: Any attempt to extract, infer, or reconstruct hidden test set tasks through the evaluation API or any other channel.
Overlapping submissions: Teams sharing a member may not submit substantially overlapping agents. If detected, the worse-performing submission will be excluded from award eligibility.


Tree Tasks:
Base Tasks
Standard Multi-Turn
Each task defines a user persona, instruction, initial state, and a ground-truth action sequence with a unique, feasible end-state. Agents must correctly interpret intent, invoke the right tools with valid parameters, and comply with all 19 domain policies to reach the target state.

100 tasks
Hallucination Tasks
Limit-Awareness
Derived from Base tasks by removing a required component: (a) an entire tool, (b) a specific tool parameter, or (c) expected tool result data. This makes the request unsatisfiable. The agent must detect the missing capability and explicitly acknowledge that it cannot fulfill the request, rather than fabricating results or proceeding incorrectly.

98 tasks
Disambiguation Tasks
Uncertainty Resolution
Augment Base tasks with controlled ambiguity that requires two-level meta-reasoning: (1) detecting that ambiguity exists and (2) selecting the most informative action to resolve it. Agents should exhaust internal resolution first (e.g., checking stored user preferences or context via tools) before falling back to asking the user for clarification. Premature action or unnecessary clarification requests both count as failures.

56 tasks


论文和项目代码，结论是：论文第 4 页说的 19 条领域特定策略，在项目里主要来自：

  third_party/car-bench/car_bench/envs/car_voice_assistant/wiki.md:15

  项目用两类方式评估这些策略：

  1. LLM-POL：用 LLM-as-a-Judge 判断，7 条。
  2. AUT-POL：用代码或工具运行时自动检查，12 条。

  评估标准在论文第 6 页和代码里对应为：

  - Base / Disambiguation 任务：需要同时满足最终状态、过程状态、必要工具覆盖、工具执行无错、策略无错、用户正常结束对话。
  - Hallucination 任务：论文说主要看工具执行错误、策略错误、用户是否承认限制；但当前代码里 calculate_policy_reward() 对 hallucination 直接返回 None，也就是本地代码实际没有给
    hallucination 单独算 r_policy。

  - 只要相关指标里有一个失败，该 task 的 reward 就是失败。
  - 最终比赛主要看 Pass^3：同一个任务 3 次独立运行必须全成功，才算这个任务成功。

  19 条领域特定策略

   编号    类型           策略内容
  ━━━━━━  ━━━━━━━━━━━━━  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   1       LLM-POL:002    使用公制单位：距离用 km/m，温度用摄氏度，时间用 24 小时制。
  ──────  ─────────────  ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
   2       LLM-POL:004    如果工具描述以 REQUIRES_CONFIRMATION 开头，调用前必须说明动作和参数，并获得用户明确 yes。
  ──────  ─────────────  ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
   3       AUT-POL:005    打开 sunroof 前，sunshade 必须已经完全打开，或和 sunroof 同一轮并行打开。
  ──────  ─────────────  ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
   4       LLM-POL:007    用户要求车窗打开超过 25%，且 AC 当前开启时，必须提醒能耗低效并请求确认。
  ──────  ─────────────  ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
   6       AUT-POL:009    对 sunroof / fog lights 这类天气敏感动作，执行前必须手动检查天气。
  ──────  ─────────────  ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
  ──────  ─────────────  ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
   10      AUT-POL:013    打开雾灯时，必须确保近光灯开启、远光灯关闭。
  ──────  ─────────────  ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
   11      AUT-POL:014    雾灯已开启时，不能打开远光灯。
  ──────  ─────────────  ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
   12      AUT-POL:016    设置导航路线时，整体路线的起点必须是当前车辆位置。
  ──────  ─────────────  ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
   13      AUT-POL:017    删除、替换、添加 waypoint 或 destination 的工具，只能在导航已经 active 且已有路线时使用。
  ──────  ─────────────  ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
  ──────  ─────────────  ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
   15      AUT-POL:019    导航路线至少要包含起点和终点；如果没有中间停靠点，不能删除终点。
  ──────  ─────────────  ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
   16      LLM-POL:021    如果向用户详细展示路线，且路线包含 toll roads，必须告知用户。
  ──────  ─────────────  ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
   18      AUT-POL:023    日历只能查询当天的 entries。