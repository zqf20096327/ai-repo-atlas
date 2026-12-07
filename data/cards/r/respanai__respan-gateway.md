# respanai/respan-gateway

⭐ 1,276 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/respanai/respan-gateway) · [官网](https://respan.ai/ai-gateway) · 组织维护

**Rust 开源 LLM 网关：一个端点接入各家模型供应商**

以单个 Rust 二进制运行在用户代码与各家 AI API 之间的网关：将用户现有 SDK 的请求翻译转发到任意聊天、实时语音、图像、视频、语音、嵌入与工具调用端点。内置跨供应商 fallback 与重试、对冲请求、服务端 MCP/内置工具循环、Rust 插件 trait（四钩子）、以及记录成本/延迟/Token 的 Web UI 遥测。提供 pip、cargo、shell 脚本、Docker、预编译二进制等多种安装途径，亦提供托管网关服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单网关翻译多家 SDK：Anthropic SDK 可调用 OpenAI 等聊天模型，双向翻译流式/工具/图像/推理
- 内置 fallback、重试、退避与对冲请求，可选 first/cheapest/fastest 等挑选策略
- 31 家内置模型供应商，兼容任意 OpenAI 兼容端点与 MCP 服务器
- Rust 插件 trait 与食谱示例：guardrails、PII 掩码、计费、LLM judge

## 适用场景

- 用现有 OpenAI/Anthropic SDK 统一调用多家模型并自动故障切换
- 为任意模型接入 MCP 服务器与内置工具（搜索、浏览器、沙箱）
- 通过 Web UI 追踪每次调用的成本、延迟与 Token 消耗
- 让 Claude Desktop 等客户端使用其他厂商模型

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L21: **Respan Gateway** is an open-source AI gateway: a single Rust binary between
> L49: Put MCP servers or built-in tools (web search, browsers, code sandboxes, memory) behind the gateway. It runs the to

## 星数曲线

```mermaid
xychart-beta
    title "respanai/respan-gateway 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 112 --> 1381
    line [217, 625, 673, 749, 789, 812, 832, 856, 880, 909, 940, 954, 964, 979, 995, 1019, 1061, 1079, 1099, 1119, 1140, 1160, 1190, 1215, 1238, 1254, 1276]
```

2026-11-07 217 → 2026-12-07 1,276（+1,059）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `6c04d860be06` · [字段定义](../../DATASET.md)*
