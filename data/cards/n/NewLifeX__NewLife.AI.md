# NewLifeX/NewLife.AI

⭐ 25 · C# · MIT · 推送 2027-01-01 · [GitHub](https://github.com/NewLifeX/NewLife.AI) · 组织维护 · 中文 README

**面向 .NET 开发者的 LLM 统一接入库：封装 47 家模型供应商**

NewLife.AI 是 .NET 生态的 AI 基础库，通过统一 IChatClient 接口封装 47 家内置 LLM 供应商（10 个专属客户端 + 37 个 OpenAI 兼容适配器），支持函数调用、MCP 服务端/客户端、流式输出、多模态、多 Agent 与用户记忆演化。附带基于 ASP.NET Core 的多模型 Web 聊天应用 NewLife.ChatAI（含多协议 AI 网关），可独立部署或经 NuGet 嵌入既有项目；另提供 VS Code 扩展将多家供应商接入 Copilot Chat。支持 net45→net11.0 与 NativeAOT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 IChatClient 接口封装 47 家供应商、6 种协议，一行代码切换
- 内置函数调用、MCP 服务端/客户端契约、多 Agent（GroupChat/ParallelGroupChat）
- NewLife.ChatAI 提供多协议 AI 网关与开箱即用 Web 聊天前端
- 31 种运行时语言本地化，NativeAOT 就绪

## 适用场景

- 在 .NET 项目中统一接入多家 LLM 供应商并随时切换
- 自建带鉴权、配额与用量统计的多协议 AI 网关
- 构建带工具调用与多 Agent 协作的 .NET 应用
- 在 VS Code Copilot Chat 中使用自选模型并跟踪用量成本

## 场景标签

`多智能体` `多模态` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L22: **NewLife.AI** is an open-source AI foundation library for the .NET ecosystem, providing a unified `IChatClient` in
> L34: - **47 Built-in AI Providers, 6 Protocols**: OpenAI / Anthropic / Gemini / Tongyi DashScope / Ollama / AWS Bedrock 
> L150: NewLife.ChatAI includes a built-in multi-protocol AI gateway. By default it runs as a pure forwarding gateway (aut

## 星数曲线

```mermaid
xychart-beta
    title "NewLifeX/NewLife.AI 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-16", "2027-01-02"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 25]
```

2026-12-04 23 → 2027-01-02 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7298b2d0ac62` · [字段定义](../../DATASET.md)*
