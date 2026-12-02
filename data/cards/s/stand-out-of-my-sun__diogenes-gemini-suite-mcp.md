# stand-out-of-my-sun/diogenes-gemini-suite-mcp

⭐ 3 · JavaScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/stand-out-of-my-sun/diogenes-gemini-suite-mcp) · [官网](https://diogenesgateway.com#mcp-packages) · 个人维护

**通过 MCP 无账号调用 Google Gemini 模型与 AI agent 的工具套件**

一个基于 Model Context Protocol（streamable-http）的 MCP 工具包，由 Diogenes Microservice Gateway 提供后端，暴露 15 个 gemini-suite 工具，用于访问 45 个 Google Gemini 模型与多个 AI agent（Antigravity、Deep Research、Computer Use、Veo 3、Lyria 3 等），覆盖文本生成、嵌入、多模态分析、图像/视频/音乐生成、TTS、机器人轨迹规划等能力。无需 Google 账号或 API key，按调用以 L402/x402/MPP 协议结算（sats 计费），支持法币预充值与 session key。提供一键安装脚本配置 Cursor、Claude Desktop、Zed、Windsurf，或经 npx 以 stdio 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个 MCP 工具访问 45 个 Gemini 模型与多个 agent
- 无需 Google 账号或 API key，经 L402/x402/MPP 按次结算
- 一键安装脚本自动配置 Cursor/Claude Desktop/Zed/Windsurf
- 每个工具支持 '?demo=true' 演示模式与 32 KB 上限的无状态边缘调用

## 适用场景

- 在 MCP 客户端中接入 Gemini 文本生成、嵌入与多模态分析
- 用 agent 工具执行多步研究调查或桌面 GUI 自动化
- 生成图像、视频、音乐与语音等创意资产
- 为 RAG 索引生成 Gemini 语义向量嵌入

## 场景标签

`GUI 自动化` `图像生成` `视频生成` `语音合成` · 领域:效率与自动化

## 证据(README 行号)

> L9: **Diogenes Gemini Suite & AI Agents MCP** is a focused, zero-bloat Model Context Protocol (`streamable-http`) packag
> L11: Instead of loading all 108 gateway endpoints into your LLM's context window, installing this package exposes **only

## 星数曲线

```mermaid
xychart-beta
    title "stand-out-of-my-sun/diogenes-gemini-suite-mcp 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `a90daf3f9752` · [字段定义](../../DATASET.md)*
