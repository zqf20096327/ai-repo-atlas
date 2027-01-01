# Phenzic/shiplogue

⭐ 13 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Phenzic/shiplogue) · [官网](https://shiplogue.dev/) · 组织维护

**给开发者把编码与 AI agent 活动自动汇编成每日站会草稿的工具**

本地优先的开发者工具：从 IDE（Git 提交、文件保存）、GitHub 活动（已合并 PR、被指派 issue）以及 AI coding agent 会话中持续捕获工作记录，汇编为 Done/Next/Blockers 结构化站会草稿，并对草稿中的路径、PR、issue 引用进行核实，无支撑的提及会被移除。用户审阅后可发布或定时投递到 Slack、Discord、Teams。分发形态包括 Claude Code 插件、Cursor 插件、VS Code/Open VSX 扩展与 npm Agent CLI。原始 prompt、转录与文件内容留在本机；启用 Cloud 后仅同步草稿与元数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从 Git、文件保存、GitHub 与 AI agent 会话多源捕获并生成结构化站会草稿
- 草稿中的具体声明与捕获活动核对，移除无支撑内容
- 默认使用 Ollama 本地推理，无需 API key
- 多渠道投递 Slack/Discord/Teams，发布前需用户批准

## 适用场景

- 每天写站会更新时由工具代为起草再人工审阅
- 让站会内容基于真实的提交、PR 与 agent 会话记录
- 隐私敏感团队默认本地推理生成日报

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Your commits, file saves, GitHub activity, and AI-agent sessions are captured as
> L216: - **Ollama** (default) — fully local, no API key needed

## 星数曲线

```mermaid
xychart-beta
    title "Phenzic/shiplogue 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-13", "2026-12-17", "2027-01-01"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-04 10 → 2027-01-01 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `96487f602483` · [字段定义](../../DATASET.md)*
