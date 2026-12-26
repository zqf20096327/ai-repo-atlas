# TONresistor/teleton-agent

⭐ 101 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/TONresistor/teleton-agent) · 个人维护

**面向 Telegram 用户的自主 AI Agent 平台，集成 TON 区块链操作**

以 Telegram（用户账号 MTProto 或 Bot API）为交互界面的自主 AI Agent：内置 147 个常驻工具加 5 个可选系统工具，覆盖消息、媒体、TON 钱包、DEX 交换、DNS 拍卖等类别；采用思考-行动-观察的 agentic loop，配 sqlite-vec 向量加 FTS5 关键词的混合 RAG 记忆、上下文自动压缩与 Tool RAG。支持 16 个 LLM 提供商热切换、MCP 工具服务器接入、Plugin SDK 扩展、定时任务与心跳唤醒，提供 WebUI 管理面板与 Management API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 147 个内置工具分 9 类：Telegram、TON/Jettons、STON.fi 与 DeDust DEX、TON DNS 等
- 16 个 LLM 提供商，160+ 模型，可在仪表盘或 CLI 热切换
- 混合 RAG 记忆：向量（sqlite-vec）+ 关键词（FTS5），含自动压缩与观察掩码
- MCP 客户端支持 stdio/SSE/Streamable HTTP 与自动发现，含 Plugin SDK

## 适用场景

- 在 Telegram 对话中直接管理 TON 钱包、查询余额、执行 DEX 交换
- 把个人 Telegram 账号接入带记忆与工具调用的常驻 Agent
- 通过 MCP 或 Plugin SDK 为 Agent 扩展自定义工具
- 用定时任务和心跳机制让 Agent 周期性执行检查与汇报

## 场景标签

`聊天机器人` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12:  Teleton is an autonomous AI agent for Telegram (user account or bot). It loops with tools, keeps hybrid RAG memory
> L17:  <ins>Agentic Loop</ins> Think, act, observe, repeat until shit gets done
> L55: |**Multi-Provider LLM**|16 providers, hot-swap from dashboard or CLI|

## 星数曲线

```mermaid
xychart-beta
    title "TONresistor/teleton-agent 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-06", "2026-12-09", "2026-12-14", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 96 --> 103
    line [97, 98, 99, 100, 102, 101, 101]
```

2026-11-27 97 → 2026-12-26 101（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `858b513943cd` · [字段定义](../../DATASET.md)*
