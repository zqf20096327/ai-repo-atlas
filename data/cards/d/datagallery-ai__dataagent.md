# datagallery-ai/dataagent

⭐ 666 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/datagallery-ai/dataagent) · [官网](https://datagallery-ai.github.io/dataagent/) · 组织维护 · 中文 README

**企业数据分析 AI agent 工作台：自然语言提问并保留执行痕迹**

开源数据分析 AI 工作台，将数据源、知识、工具与 agent 运行时整合到一个可治理的工作区。用户以自然语言提问，agent 调用配置的工具分析输入（本地文件目录、NL2SQL 数据库、外部语义服务），生成的文件、会话结果与模型/工具调用日志和 trace 均保留在会话中，可恢复会话继续追问。支持自托管部署、服务器端按工具配置多模型。提供 Web 工作台与终端 TUI 两种界面，并可通过 REST、AG-UI、A2A 集成到自有应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自托管部署，服务器配置中可为默认模型与各工具分别配置模型
- NL2SQL 数据库问答与本地文件目录分析
- 会话可恢复，保留生成文件与模型/工具调用日志 trace
- Web 工作台、终端 TUI 双界面，REST/AG-UI/A2A 集成接口

## 适用场景

- 用自然语言分析本地数据文件并留存输出
- 对数据库提问做 NL2SQL 交互式分析
- 通过 trace 审计模型的工具与调用过程
- 将数据分析 agent 集成进自有应用

## 场景标签

`数据分析` `Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An enterprise-grade data agent
> L27: - **Self-hosted deployment and multi-model support.** Run DataAgent on your own machine or server. Configure the de
> L50: 2. **Run the analysis.** The agent uses the available tools to analyze inputs and saves generated files in the sess

## 星数曲线

```mermaid
xychart-beta
    title "datagallery-ai/dataagent 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-26"]
    y-axis "stars" 657 --> 762
    line [749, 748, 749, 750, 751, 752, 754, 699, 698, 700, 667, 665, 666, 666]
```

2026-11-27 749 → 2026-12-26 666（-83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5b2305444817` · [字段定义](../../DATASET.md)*
