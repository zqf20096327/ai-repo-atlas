# markusbegerow/powerbi-chat-semantic-model

⭐ 21 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/markusbegerow/powerbi-chat-semantic-model) · [官网](https://markus-begerow.de/linktree) · 个人维护

**给 Power BI 用户提供语义模型的 AI 对话分析工具**

Electron 桌面应用，作为 Power BI External Tool 集成：通过 XMLA 端点与 ADOMD.NET 桥连接 Power BI Desktop 的语义模型，读取表、列、度量值、关系与样本数据；用户在聊天界面提问，由 OpenAI 或兼容 API（含 Azure OpenAI、本地 LLM 端点）生成模型解读与 DAX 查询，并可直接执行 DAX。限制：仅支持 Windows 与 Power BI Desktop，需自备 API key，需构建 .NET 桥 DLL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 XMLA 自动连接打开中的 Power BI Desktop 报表并读取元数据与样本数据
- AI 生成 DAX 查询并从聊天界面直接执行（带 DAX 校验器）
- 支持 OpenAI、Azure OpenAI 及本地 LLM 端点等兼容 API 配置
- 连接状态实时监测与健康检查

## 适用场景

- 在聊天中询问当前语义模型里有哪些表、度量值和关系
- 让 AI 生成 DAX 查询并直接执行查看结果
- 为销售数据模型编写同比增长度量值

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: Power BI Chat is an Electron-based desktop application that integrates directly with Power BI Desktop as an External
> L14: - **AI-Powered Assistant** - Uses OpenAI or compatible APIs to provide intelligent insights about your data model

## 星数曲线

```mermaid
xychart-beta
    title "markusbegerow/powerbi-chat-semantic-model 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-27 21 → 2026-12-26 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `42d734c3cc2f` · [字段定义](../../DATASET.md)*
