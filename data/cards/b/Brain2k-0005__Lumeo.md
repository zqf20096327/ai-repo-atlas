# Brain2k-0005/Lumeo

⭐ 27 · C# · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Brain2k-0005/Lumeo) · [官网](https://lumeo.nativ.sh/) · 个人维护

**给 .NET/Blazor 开发者的 shadcn 风格 UI 组件库（225 个组件）**

面向 Blazor Server 与 WASM 的 MIT 许可组件库，提供 225 个组件，覆盖表单、DataGrid、日历/甘特图、30+ ECharts 图表、流程画布与移动端适配；支持 Tailwind CSS v4、8 主题+暗色模式、14 语言本地化与 RTL。关键机制：可经 NuGet 安装核心+可选卫星包，也可用 Lumeo.Cli 将组件源码复制进项目自定义（含无 NuGet 依赖的 eject 模式）；另提供 dotnet new 模板、面向 LLM 代码生成的 MCP server 与可移植 Agent Skill。要求 .NET 8+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 225 个组件，支持 Blazor WASM 与 Server，.NET 8+
- NuGet 安装或 Lumeo.Cli 复制源码（shadcn 风格 vendoring，含 eject 模式）
- AI 组件原语：PromptInput、StreamingText、AgentMessageList、ToolCallCard 等
- MCP server 提供 13 个工具辅助 LLM 生成 Lumeo 标记代码

## 适用场景

- Blazor 企业应用中搭建表单、表格、图表与仪表盘
- 把组件源码复制进仓库自行定制
- 配置 MCP server 让 AI 编码工具生成正确的 Lumeo 标记

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L32: - **225 components** — accessible UI primitives, Blazor WASM & Server
> L34: - **AI primitives** — `PromptInput`, `StreamingText`, `AgentMessageList`, `ToolCallCard`, `ReasoningDisplay`

## 星数曲线

```mermaid
xychart-beta
    title "Brain2k-0005/Lumeo 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-17", "2026-12-23", "2026-12-25"]
    y-axis "stars" 23 --> 28
    line [24, 25, 26, 27, 27]
```

2026-11-26 24 → 2026-12-25 27（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `48f5a6e8f03b` · [字段定义](../../DATASET.md)*
