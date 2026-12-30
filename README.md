# AppPilot

**面向移动团队的反馈 / 崩溃 / 发布分诊 Agent——带证据、审批与审计。**

> 公开构建中 · 目标关卡 F10（v0.1）与 F13（v1.0）· README 会随每一层交付更新。

## 当前状态

- F7–F10：Agent Loop、LangGraph 状态机、MCP 工具、人工审批、评测与 trace
- F11–F13：生产化、队列 / 幂等 / 恢复、审计、成本控制

## 计划范围

- 导入应用评论、崩溃聚类与发布文档（仅使用合成数据或公开数据）
- Agent 检索证据并生成带引用的风险摘要
- 默认只读；写入工具必须经过人工审批
- 幂等建单、审计日志、失败恢复、成本 / 延迟评测

基于 FastAPI、Next.js、PostgreSQL/pgvector、Redis、LangGraph 和 MCP。

作品集：[hanzhongshuai.github.io/ai](https://hanzhongshuai.github.io/ai/)

---

### English summary

An agent for mobile feedback / crash / release triage, with evidence, human approvals and audit. Building in public; target gates F10 and F13. Synthetic or public data only.
