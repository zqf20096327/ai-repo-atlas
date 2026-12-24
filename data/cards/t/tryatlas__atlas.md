# tryatlas/atlas

⭐ 9,052 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/tryatlas/atlas) · [官网](https://www.tryatlas.cc/) · 组织维护

**为工程团队记录、追踪并统一查询多个编码 agent 会话的工具**

Atlas 提供 agent 可见性与控制层：将团队运行的多个编码 agent（Claude Code、Codex 等）的每次会话记录到本地 .atlas/sessions.db，并把 commit 以 checkpoint 形式回链到产生它的会话，支持 rebase/amend 后链接重建。提供桌面应用（macOS/Windows/Linux）与 atlas-cli 两种形态，含共享 agent 记忆（本地嵌入+HNSW 索引）、@ 提及上下文注入、团队时间线协作、成本/token 用量统计；本地模式无需账号与网络。要求 macOS 11+ / Windows 10+ (x64) / x86-64 Linux（WebKitGTK 4.1）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话记录与 commit checkpoint 回链，链接可在 rebase/amend 后通过 patch-id 对账重建
- 设备端共享 agent 记忆：本地嵌入与 HNSW 语义检索，跨 agent 共享 CLAUDE.md/AGENTS.md 上下文
- 通过 ACP 运行外部 agent，并可从 ACP 注册表拉起 Cursor、OpenCode、Kilo Code 等
- 本地优先：会话写盘前脱敏密钥，本地模式完全离线且无需账号

## 适用场景

- 追踪生产事故由哪位成员的哪次 agent 会话引入
- 团队在同一时间线上查看、评论彼此的 agent 会话
- 按项目、成员、模型统计 agent 的 token 消耗与提交成本

## 场景标签

`Agent 记忆` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L7: The agentic visibility & control layer your SDLC was missing.
> L43: **Atlas CLI.** Happy in your terminal? `atlas-cli` hooks into the agents you already run (Claude Code, Codex, Curso
> L89: With session capture on (it's off until you turn it on per project), Atlas records every agent session locally in `

## 星数曲线

```mermaid
xychart-beta
    title "tryatlas/atlas 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 9040 --> 9190
    line [9178, 9167, 9158, 9145, 9130, 9114, 9105, 9092, 9091, 9084, 9080, 9075, 9074, 9066, 9065, 9070, 9072, 9069, 9066, 9064, 9063, 9062, 9060, 9054, 9057, 9052]
```

2026-11-25 9,178 → 2026-12-24 9,052（-126）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `7ce980d7088e` · [字段定义](../../DATASET.md)*
