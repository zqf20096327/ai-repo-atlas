# Surya-Hariharan/Velune-CLI

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Surya-Hariharan/Velune-CLI) · [官网](https://velune-cli.vercel.app/) · 个人维护

**终端里的本地优先 AI 编码 agent，支持本地与云端模型**

开源 CLI 工具，读取项目代码、回答问题、编辑文件并运行命令，用户逐项审批变更 diff 并可回退。支持 19 个模型适配器（5 本地 14 云端），默认用本地模型时代码不出机器，不收集分析数据。内置五种 agent（Explorer/Implementer/Tester/Reviewer/Planner）组成的多 agent 团队机制，按 coding/planning/review/research 四类技能调度；支持 MCP 客户端与服务端、Docker/数据库/HTTP API 集成、项目记忆与 VELUNE.md 指令文件。提供 Manual/Plan/Auto 三种权限模式，当前为 beta，命令在本机非沙箱运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 19 个 provider 适配器（5 本地 14 云端），含 Ollama 本地模型
- diff 审批 + /rewind 回退，Manual 模式默认
- 多 agent 团队机制（4 种 council 技能、6 种权限档案）
- MCP 客户端与服务端，无分析数据收集

## 适用场景

- 在终端用自然语言让 AI 修改代码并逐 diff 审批
- 用本地模型处理不想外发的代码库
- 让多 agent 团队做代码评审或规划
- 通过 MCP 接入 Docker、数据库等开发工具

## 场景标签

`多智能体` `代码审查` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7:  An open-source, local-first AI engineer for your terminal.
> L99: - 🧠 **A team when you want one.** `velune run` picks a skill (coding, planning, review or research) and up to five 
> L120: Velune CLI at the centre, connecting to 19 model providers (5 local and 14 cloud), to opt-in application integrati

## 星数曲线

```mermaid
xychart-beta
    title "Surya-Hariharan/Velune-CLI 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-29 18 → 2026-12-28 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `1e883456bdd1` · [字段定义](../../DATASET.md)*
