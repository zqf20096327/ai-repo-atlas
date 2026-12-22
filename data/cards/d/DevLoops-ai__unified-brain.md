# DevLoops-ai/unified-brain

⭐ 42 · Python · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/DevLoops-ai/unified-brain) · [官网](https://www.devloops.ai) · 个人维护

**给 coding agent 提供的 SQLite 持久记忆与证据检索层**

由 DevLoops 开源的框架：在编码 agent 与模型之间插入一个本地 SQLite 记忆层，把证据收集拆解为大量是非判断调用（System One 决策模型），写作者阶段可用任意 LLM。通过 MCP 接入 Cursor、OpenCode、Claude Code 等宿主，自称是任何 harness 都可挂载的感知层而非 harness。仓库含 xz 与 open62541 两个库的评测与结果文件，README 以表格列出四种配置的得分、成本与耗时，并注明能耗节省未经测量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 SQLite 持久记忆层，答案不依赖会话上下文
- 证据收集拆为数百个是非判断调用，用独立 judge 模型
- 通过 MCP 挂载到 Cursor/OpenCode/Claude Code 等宿主
- writer 阶段可用任意 LLM，judge 用 Jev 或开源 pplx-decider (27B)

## 适用场景

- 为长时间编码任务降低 token 与成本开销
- 让 agent 回答不随会话丢失项目上下文
- 对代码库或 Markdown 文档做证据式问答

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: On 24/10/2026 I have published as open source software a framework I call unified-brain: fast, cheap but also close 
> L17: The agent spawned from unified-brain runs through MCP on Cursor, OpenCode or Claude Code etc. allowing you to use i
> L19: > So to be clear here: unified-brain is not a harness but a perception layer any harness plugs in!

## 星数曲线

```mermaid
xychart-beta
    title "DevLoops-ai/unified-brain 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-12-09", "2026-12-18", "2026-12-22"]
    y-axis "stars" 36 --> 43
    line [37, 38, 39, 42, 42]
```

2026-11-23 37 → 2026-12-22 42（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `cdc4c88eff32` · [字段定义](../../DATASET.md)*
