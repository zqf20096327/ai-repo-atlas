# WildBlue58/RelayFlow

⭐ 3 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/WildBlue58/RelayFlow) · [官网](https://WildBlue58.github.io/RelayFlow/) · 个人维护 · 中文 README

**给开发者的可审批可回放的 AI Agent 工作流编排 IDE**

基于 FastAPI + LangGraph + FastMCP 的 Python Agent 工作流编排工作台，前端为 React 19 + React Flow 画布。提供持久化 Checkpoint（SQLite WAL/PostgreSQL）与 Time-Travel 分叉、三态人工审批门禁（APPROVE/OVERRIDE/REJECT，含 Dry-Run 预览、TTL 与镜像 Undo）、独立进程 FastMCP 双向护栏（C2S 拦截/S2C 脱敏）、Grounding 引用核验与 SHA-256 证据包导出、Host-Call 录制实现的 0-Token 确定性回放，以及内置 20 题 A/B 消融评测集。默认 replay 模式零 API Key 可跑通全链路，切换 live 模式接入 DeepSeek/OpenAI 兼容模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LangGraph 持久化 Checkpoint 与任意节点 Time-Travel 分叉 Diff
- 三态 HITL 审批门禁：Dry-Run 影响面预览、300s TTL、幂等镜像 Undo
- FastMCP 独立进程双向护栏：C2S 注入/越权拦截，S2C 敏感信息实时脱敏
- Host-Call 录制 + 0-Token Replay + 内置 20 题 A/B 消融评测集

## 适用场景

- 为生产环境的多步 Agent 工作流接入人工审批与回滚机制
- 录制快照后零 Token 回放，复现与调试 Agent 执行链路
- 用消融评测集量化提示词或编排改动对通过率与成本的影响
- 导出含审批签核与核验结果的可审计证据包

## 场景标签

`Agent 框架` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: **可恢复、可审批、可撤销、可评测的 Python AI Agent 工作流编排 IDE**
> L5: 将多步 Agent 从“不可复现的黑盒脚本”，升级为具备 **持久化断点、三态人工审批、双向 MCP 护栏、0-Token 确定性回放与自动化消融评测** 的生产级编排工作台。
> L96: - **零门槛体验与平滑切真**：默认 `DEMO_MODE=replay` 无需任何 API Key 即可跑通完整 FastAPI + LangGraph + FastMCP + AG-UI 链路；配置 `.env` 设 `DE

## 星数曲线

```mermaid
xychart-beta
    title "WildBlue58/RelayFlow 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `1888b113f81d` · [字段定义](../../DATASET.md)*
