# VedAstro/Vedic-Astrology-AI-MCP-Server

⭐ 14 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/VedAstro/Vedic-Astrology-AI-MCP-Server) · [官网](https://vedastro.org/MCPServerApp.html) · 组织维护

**把 AI 助手接入 Vedic 占星工具的 MCP 服务器适配器**

实现 MCP 协议的 Node.js 适配器，将 AI 客户端连接到 VedAstro API，提供星盘预测、Kuta 合盘、Chaldean 数字命理、行运、Dasa 周期、出生时间估计与占时问卜（horary）等 8 个工具。支持免费托管 URL（每 IP 每分钟 5 次调用）与本地运行（需 Node.js 22+，走 VedAstro 免费层 REST 配额，订阅者可设 API key），通过 Streamable HTTP 或 stdio 连接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个 MCP 工具覆盖星盘预测、合盘、数字命理、行运、Dasa、出生时间估计与 horary
- 提供免费托管 MCP URL，无需账号、密钥或下载
- 支持 ChatGPT 自定义插件、Claude 连接器、VS Code mcp.json 三种客户端接入方式
- 本地适配器通过 stdio 运行，可配置 VEDASTRO_API_KEY 订阅通道

## 适用场景

- 在支持 MCP 的 AI 客户端中直接生成 Vedic 星盘解读与合盘报告
- 通过对话让 AI 查询当前行运与 Dasa 周期
- 为名字计算 Chaldean 数字命理
- 用 horary 工具对具体问题做 Ashtamangala 问卜

## 场景标签

 · 领域:占星/生活娱乐工具

## 证据(README 行号)

> L5: Connect an AI assistant to the VedAstro API for Vedic horoscope readings, Kuta compatibility, Chaldean numerology, p
> L11: |🌐 Hosted free|Paste the public MCP URL into your AI client.|All tools. Five tool calls per minute per source IP. N
> L87: For programmatic clients, connect using Streamable HTTP or stdio and call `tools/list` for the current input schema

## 星数曲线

```mermaid
xychart-beta
    title "VedAstro/Vedic-Astrology-AI-MCP-Server 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-28", "2026-12-30"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-12-01 12 → 2026-12-30 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c68c9114157a` · [字段定义](../../DATASET.md)*
