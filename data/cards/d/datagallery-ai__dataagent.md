# datagallery-ai/dataagent

⭐ 667 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/datagallery-ai/dataagent) · [官网](https://datagallery-ai.github.io/dataagent/) · 组织维护 · 中文 README

**自托管数据分析 Agent 工作台：自然语言提问并保留结果与执行记录**

DataAgent（DataFoundry）是开源数据分析 AI 工作台，将数据源、知识、工具与 agent 运行时整合到一个可治理的工作区。用户以自然语言定义任务，agent 调用配置的工具分析本地输入目录或数据库（NL2SQL），生成的文件与执行轨迹保存在会话中，可恢复会话追问或取回文件。支持自托管部署、按工具单独配置模型，通过 REST/AG-UI/A2A 或 Python SDK 集成到自有应用，提供 Web 工作台与终端 TUI 两种界面。需 Git、Node.js 22.12+ 与 uv，从源码脚本部署。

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

- Web 工作台与终端 TUI 双界面，共享同一服务端会话
- NL2SQL 数据库问答与本地文件目录分析
- 会话可恢复，保留生成文件与模型/工具调用日志轨迹
- REST、AG-UI、A2A、Python SDK 集成接口，支持 MCP 与插件扩展

## 适用场景

- 用自然语言查询数据库并取回分析结果文件
- 通过 SSH 在终端里运行数据分析任务
- 把数据分析 agent 集成到自己的应用中
- 自托管部署并按工具配置不同模型

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L27: - **Self-hosted deployment and multi-model support.** Run DataAgent on your own machine or server. Configure the de
> L41: Set `LLM_MODEL`, `LLM_BASE_URL`, and `LLM_API_KEY` for your OpenAI-compatible model in the DataAgent Home `.env` (d
> L55: Use the Web workbench for day-to-day analysis and file previews, or the TUI when working from a terminal or over SS

## 星数曲线

```mermaid
xychart-beta
    title "datagallery-ai/dataagent 星数(近 17 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 659 --> 762
    line [742, 743, 744, 746, 748, 749, 748, 749, 750, 751, 752, 754, 699, 698, 700, 667, 667]
```

2026-11-18 742 → 2026-12-17 667（-75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `eb2e13d4d0fe` · [字段定义](../../DATASET.md)*
