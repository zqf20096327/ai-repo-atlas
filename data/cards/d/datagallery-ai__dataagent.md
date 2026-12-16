# datagallery-ai/dataagent

⭐ 667 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/datagallery-ai/dataagent) · [官网](https://datagallery-ai.github.io/dataagent/) · 组织维护 · 中文 README

**企业级数据分析 Agent 工作台：自然语言提问并管理会话产出**

开源数据分析 AI 工作台，将数据源、知识、工具与 agent 运行时统一到受治理的工作区。用户以自然语言提问，agent 调用配置的工具分析本地文件或数据库（NL2SQL），生成的文件与执行轨迹保存在会话中，可恢复会话继续追问。提供 Web 工作台、终端 TUI（Ink）两种界面，并可通过 REST、AG-UI、A2A 或 Python SDK 集成到自有应用。自托管部署，需 Git、Node.js 22.12+ 与 uv，通过源码脚本启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自托管部署并支持多模型配置（默认模型与工具级模型）
- 支持本地文件目录输入、NL2SQL 数据库问答、外部语义服务接入
- 会话可恢复，保留生成文件、日志与模型/工具调用轨迹
- Web 工作台与终端 TUI 共享同一服务器与会话，并提供 REST/AG-UI/A2A/Python SDK 集成

## 适用场景

- 用自然语言分析本地文件并取回生成结果
- 通过 NL2SQL 向数据库提问业务数据问题
- 检查日志与轨迹以排查模型和工具调用过程
- 将数据分析 agent 集成到自己的应用中

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3:  An enterprise-grade data agent
> L4:  Ask questions in natural language and keep results, generated files, and execution traces in the session.
> L50: 2. **Run the analysis.** The agent uses the available tools to analyze inputs and saves generated files in the sess

## 星数曲线

```mermaid
xychart-beta
    title "datagallery-ai/dataagent 星数(近 17 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 659 --> 762
    line [741, 742, 743, 744, 746, 748, 749, 748, 749, 750, 751, 752, 754, 699, 698, 700, 667]
```

2026-11-17 741 → 2026-12-16 667（-74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `6bb422c8a634` · [字段定义](../../DATASET.md)*
