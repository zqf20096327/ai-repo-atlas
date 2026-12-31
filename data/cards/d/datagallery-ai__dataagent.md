# datagallery-ai/dataagent

⭐ 667 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/datagallery-ai/dataagent) · [官网](https://datagallery-ai.github.io/dataagent/) · 组织维护 · 中文 README

**企业数据分析 AI Agent 工作台：自然语言提问并留存结果**

自托管的 AI 数据分析工作台，将数据源、知识、工具与 Agent 运行时整合到统一的可治理工作区。用户以自然语言提问，Agent 调用已配置的工具分析输入，生成的文件、结果与执行轨迹保存在会话中，可恢复会话继续追问。提供 Web 工作台与 Ink 终端 TUI 两种界面，均连接同一服务器；集成侧提供 REST、AG-UI、A2A 及插件与 MCP 扩展。需 Git、Node.js 22.12+ 与 uv，从源码部署，通过 OpenAI 兼容接口配置模型。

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

- 自托管部署，服务器配置中可设置默认模型与各工具独立模型
- NL2SQL 数据库问答、本地目录文件分析、外部语义服务接入
- 会话可恢复，输出文件与日志轨迹可查看模型和工具调用
- Web 与 TUI 双界面，REST/AG-UI/A2A 供应用集成

## 适用场景

- 用自然语言分析本地文件并取回生成的结果文件
- 对数据库提问做 NL2SQL 分析
- 通过 SSH 在终端中使用 TUI 执行数据分析
- 把数据分析 Agent 集成进自己的应用

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3:  An enterprise-grade data agent
> L27: - **Self-hosted deployment and multi-model support.** Run DataAgent on your own machine or server. Configure the de
> L51: 2. **Run the analysis.** The agent uses the available tools to analyze inputs and saves generated files in the sess

## 星数曲线

```mermaid
xychart-beta
    title "datagallery-ai/dataagent 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-30", "2026-12-31"]
    y-axis "stars" 657 --> 762
    line [748, 749, 750, 751, 752, 754, 699, 698, 700, 667, 665, 666, 668, 667]
```

2026-12-02 748 → 2026-12-31 667（-81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `33fcfb7cd189` · [字段定义](../../DATASET.md)*
