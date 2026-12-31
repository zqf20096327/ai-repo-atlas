# juyterman1000/entroly

⭐ 500 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/juyterman1000/entroly) · [官网](https://juyterman1000.github.io/entroly/docs/index.html) · 个人维护

**给编码 agent 与 LLM 应用做上下文管理与输出核验的本地工具层**

Entroly 是本地优先的上下文与可靠性工具：在 token 预算内选取证据片段，生成 Context Receipts 记录保留与省略的内容，支持从本地存储按字节恢复被省略的源码；WITNESS 将回答与源证据对照标记待核验声明；entroly-work resume 可在更换 agent 后从仓库证据重建未完成工作。通过 MCP、prompt hook 或本地代理接入多种编辑器与 CLI，另提供 SDK 供应用内调用。Apache-2.0，本地运行无需 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- token 预算内的上下文选取与省略内容按字节精确恢复
- Context Receipts 记录保留/省略内容及原因
- WITNESS 对照源证据核验声明，支持 CI 中 fail-closed 验证
- 跨 agent 任务续接（entroly-work resume）与多 host 状态汇总

## 适用场景

- 为编码 agent 压缩上下文并找回被预算省略的代码行
- 核验 agent 产出是否符合规则与源文件
- 中途更换 agent 时恢复未完成的工作状态
- 通过本地代理管理模型输入 token 开销

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L54:  Open source. Works through VS Code, Claude Code, Cursor, Codex, OpenClaw, GitHub Copilot, Aider, and OpenAI/Anthro
> L96: **How does it connect?** Verified prompt hooks run before the model plans.
> L193: |**"I use Node, not Python."** *(npm user)*|`npm install -g entroly && entroly init`|Node/WASM CLI, dual ESM/CJS +

## 星数曲线

```mermaid
xychart-beta
    title "juyterman1000/entroly 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 488 --> 501
    line [489, 491, 492, 493, 495, 496, 495, 496, 497, 498, 499, 500]
```

2026-12-02 489 → 2026-12-31 500（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b9e6899c3ea8` · [字段定义](../../DATASET.md)*
