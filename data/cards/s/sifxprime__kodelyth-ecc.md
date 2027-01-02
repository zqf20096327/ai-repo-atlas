# sifxprime/kodelyth-ecc

⭐ 13 · JavaScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/sifxprime/kodelyth-ecc) · [官网](https://ecc.kodelyth.com) · 个人维护

**面向 12 种 AI 编码工具的多 agent 技能包安装器**

为 Claude Code、Cursor、Windsurf、Codex 等 12 个 AI 编码平台安装 71 个专家 agent、196 个技能、104 个斜杠命令与 44 条 hook 的工具包。通过 npm 全局安装后按 --target 写入对应工具的配置目录；内置语义意图路由、本地 BM25 自学习记忆、MCP server（16 工具）、RTK 输入压缩与 Terse 输出压缩、158 语言代码库图谱。数据全部留在本地，无遥测；需 Node.js 18+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一条命令向 12 个 AI 平台写入 agents/skills/commands/hooks
- 语义意图路由：自然语言描述自动选择 agent
- 本地 BM25 记忆 + MCP server（16 工具）
- RTK 输入压缩与 4 级 Terse 输出压缩

## 适用场景

- 为 Claude Code 一键配置专家 agent 与斜杠工作流
- 在多个 AI IDE 间共享同一份项目记忆
- 压缩 token 消耗的输入/输出管道
- 红队或企业合规场景的预置 bundle

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Kodelyth ECC** is a production-grade AI coding toolkit for Claude Code, Cursor, Windsurf, Codex, Antigravity, Kiro
> L72: Most "AI agent kits" are folders of markdown files you have to remember the names of. **ECC is infrastructure** — a

## 星数曲线

```mermaid
xychart-beta
    title "sifxprime/kodelyth-ecc 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-21", "2027-01-02"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-04 12 → 2027-01-02 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3126b0f6536a` · [字段定义](../../DATASET.md)*
