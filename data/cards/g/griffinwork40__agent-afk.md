# griffinwork40/agent-afk

⭐ 72 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/griffinwork40/agent-afk) · [官网](https://agentafk.com) · 个人维护

**可离开键盘的自主编码 agent：托管任务、自校验、完成后通知**

本地运行的 CLI 编码 agent，提供 REPL、一次性命令、常驻 daemon 和 Telegram bot 四种交互面，共享同一会话管理器。核心机制：daemon 无头执行长任务并在完成后通过 Telegram 通知；跨会话记忆分 hot memory（markdown 注入系统提示）与 SQLite/FTS5 事实档案两层；内置 /mint、/diagnose 等编排技能派发子代理并行工作。限制：需 Node 22/24/26 特定版本段，且 23.x/25.x 被排除。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四种交互面（REPL/chat/daemon/Telegram）共享同一会话管理器与记忆
- 两层记忆：hot memory 注入提示 + SQLite FTS5 全文检索事实档案
- /mint 技能按 spec→research→plan→build→verify→ship 流水线派发子代理
- local 模型槽可指向 Ollama、LM Studio 或任何 OpenAI 兼容后端

## 适用场景

- 睡前把功能开发任务交给 daemon，完成后收到 Telegram 通知
- 让 agent 并行尝试多种实现方案并按测试/lint 结果选优
- 跨会话保留项目约定、决策与工作流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: npm install -g agent-afk    # Node 22.22.2–22.x, 24.15–24.x, or 26+ (23.x and 25.x excluded)
> L39: - **Chat from your terminal** — `afk` for an interactive REPL with full tool access (god of your computer).
> L63: |Models|Anthropic only|Any provider — Anthropic, OpenAI, local models|

## 星数曲线

```mermaid
xychart-beta
    title "griffinwork40/agent-afk 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-15", "2026-12-18", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 66 --> 73
    line [67, 68, 69, 70, 71, 72, 72]
```

2026-12-04 67 → 2027-01-02 72（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1b82e26c8633` · [字段定义](../../DATASET.md)*
