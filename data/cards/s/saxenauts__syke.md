# saxenauts/syke

⭐ 62 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/saxenauts/syke) · [官网](https://dev.mysyke.com) · 组织维护

**为多 harness 编码代理提供跨设备自学习记忆的常驻 agent**

Syke 是常驻后台的记忆 agent：每台机器运行一个实例，定期（每 15 分钟 wake）读取本机编码代理的活动记录，用 SQLite+FTS5（无 embeddings）维护记忆图，并自我改写 OPERATING.md 与 skills/ 来学习自身工作方式，改动需用户一键批准。支持 9 种 harness 的读取适配、SSE 流式问答、并行后台 worker，以及基于 NIP-59 加密中继的多设备 mesh（手机/其他电脑配对接入）。需 Python 3.12+，pre-1.0，Windows 实验性支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读取 9 种 harness 的本地历史，跨 harness 延续工作上下文
- 自学习机制：自写 OPERATING.md 与 skills/，改动经 1-tap 批准
- SQLite+FTS5 记忆图，不使用 embeddings
- 基于 NIP-59 加密中继的自有设备 mesh，仅出站连接

## 适用场景

- 在 Claude Code 开始的工作切换到 Codex 时不需重新说明背景
- 让常驻 agent 汇总某台机器本周的构建与改动情况
- 通过手机批准 agent 提出的运行时变更并查看记忆页

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: **AI memory should be an agent.** Syke is an ambient, always-on harness that learns its own job.
> L41: **Wire up your agents.** `syke setup harnesses --fix` installs the Syke skill, plus session hooks where the harness
> L99: - **Reads 9 harnesses in place.** Prose Markdown adapters tell Syke where each harness keeps its history and how to

## 星数曲线

```mermaid
xychart-beta
    title "saxenauts/syke 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 59 --> 63
    line [60, 61, 62, 62]
```

2026-11-25 60 → 2026-12-24 62（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a89ac75edc6c` · [字段定义](../../DATASET.md)*
