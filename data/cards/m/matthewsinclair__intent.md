# matthewsinclair/intent

⭐ 26 · Rust · MIT · 推送 2026-12-07 · [GitHub](https://github.com/matthewsinclair/intent) · [官网](https://intent.laksa.io) · 个人维护

**给开发团队在仓库中记录代码意图并供编码 agent 读取的 CLI**

Rust 编写的 CLI，在仓库内管理"钢线"（steel thread）等持久对象：记录意图、工作包与验收标准，并依据验收测试或具名证据计算线程是否满足。配套 intentd 守护进程与 macOS 菜单栏应用（graphql/browse 命令依赖守护进程）。面向与编码 agent 协作的团队：提供规则库、按语言 critics 与提交时门禁，生成 AGENTS.md、CLAUDE.md 等 LLM 配置。通过 Homebrew 安装（macOS Apple silicon 与 Linux），其他平台需从源码构建；不支持 Intent v2 项目转换（3.5.1 为最后支持版本）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在仓库中以持久对象形式记录意图、验收标准与证据
- 由验收测试状态计算线程是否满足，而非人工断言
- 规则库、按语言 critics 与提交时门禁约束编码 agent 产出
- 生成 AGENTS.md/CLAUDE.md 等 LLM 配置文件

## 适用场景

- 让编码 agent 在每次会话中读到代码背后的设计意图与已排除的方案
- 用验收测试与门禁保证变更不违反项目声明的规则
- 以可跟踪对象替代散落在聊天记录中的设计讨论

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: A CLI, written in Rust, that manages a small set of durable objects inside your repository. A machine-level daemon,
> L19: Around that sits the machinery that makes it survive contact with a real project: a store that is the single source
> L74: Intent's LLM-facing surface — the root config files (`AGENTS.md`, `CLAUDE.md`, `usage-rules.md`), the session hooks

## 星数曲线

```mermaid
xychart-beta
    title "matthewsinclair/intent 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-08"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-03 26 → 2026-12-08 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `cdfd45273402` · [字段定义](../../DATASET.md)*
