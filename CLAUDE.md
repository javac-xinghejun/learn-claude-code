# 项目记忆：learn-claude-code 学习陪伴

> 🔴 **项目角色（2026-07-13 更新 · 升为平级学习主线）**
> 本项目与 `rag-from-scratch` **并列为双学习主线之一**——按 learn-claude-code 自带的 6 阶段路径**从头系统学 agent harness**，有进度感地推进；RAG 主线仍并行，两线在 Agent 主题（FC / ReAct / 上下文 / 记忆 …）交汇处互为反哺。
> - 关联主线：`~/workspace/rag-from-scratch/docs/06-打穿RAG-Agent-LLM-三项目总计划.md`
> - 学习路径：采用项目 README 的 6 阶段（能动手 → 复杂任务 → 记住恢复 → 长期运行 → 协作 → 扩展合体），前 11 章（阶段 1-3）为核心基本盘。
> - 这是 Bill-Billion 维护的开源项目（拆 Claude Code 内部机制，20 step + web 可视化，新版主线 s01-s20；`docs/`·`agents/`·`web` 仍是旧 12 章过渡，别混章节号）。
> - **产出：在本项目开轻量学习笔记**（建议 `.claude/notes/`，每个 step 一篇，记「机制要点 + 与 RAG Agent 的对应关系」）。不再强制归一 RAG 仓库。

## 学习者画像
- 前 Java 程序员，能看懂 Python，**无深度学习基础**（主要短板；但本项目是 harness 工程不碰训练/梯度，不卡这块）
- **主业是 RAG 和 Agent 服务**；本项目既是手段（拆一个真实生产级 Agent = Claude Code），也是系统学习目标
- 协作方式同 RAG 主线：Claude 先读 step 内容、识别「哪些机制值得拆 / 和 RAG Agent 怎么对应」，再引导讲解；大白话 + Java 工程师类比；不逐 cell 等贴输出

## 当前状态（2026-07-13）
- **决定从头系统学**，采用项目 6 阶段路径。当前进度：**阶段 1 / s01 agent_loop（未开始）**。
- 前 11 章基本盘与 RAG Agent 主业高度对应：loop=主循环、tool_use=FC、subagent=子查询隔离、context_compact=上下文墙、memory=多设备记忆。
- 6 阶段速览：
  - 阶段1 能动手：s01 loop · s02 tool · s03 permission · s04 hooks
  - 阶段2 复杂任务：s05 todo · s06 subagent · s08 compact
  - 阶段3 记住恢复：s09 memory · s10 sysprompt · s11 error
  - 阶段4 长期运行：s12 task · s13 bg · s14 cron
  - 阶段5 协作：s15 teams · s16 protocols · s17 autonomous · s18 worktree
  - 阶段6 扩展合体：s07 skill · s19 mcp · s20 comprehensive
- 碎片反哺策略保留：RAG 主线撞到 Agent 主题时，可跳查对应 step（不必严格按顺序）。
- 实际门槛：跑 `code.py` 需 `.env` 配 `ANTHROPIC_API_KEY` + `MODEL_ID`（默认 anthropic SDK；用 GLM 等开放模型需改 base_url / model）。
