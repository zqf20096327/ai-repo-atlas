# circuitorg/ai

⭐ 3 · HTML · MIT · 推送 2026-12-17 · [GitHub](https://github.com/circuitorg/ai) · [官网](https://docs.circuit.org) · 组织维护

**为 AI 助手接入 Circuit 自托管交易平台提供 MCP 清单与技能**

本仓库是 Circuit 交易平台的 AI 接入资源的开源集合：包含 MCP 服务器清单（server.json、.mcp.json 等）、面向 Claude Code/Cursor/Gemini CLI 的插件与 agent skills、参考示例。用户可将任意 MCP 客户端连接到 api.circuit.org/mcp 以读取文档、查询钱包并执行交易操作。平台交易引擎由 Selv Labs 私有维护，agent 使用确定性 TypeScript 编写，支持模拟盘（paper trading）与回测，密钥存于硬件 enclave 并可随时导出，采用 MIT 许可。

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

- 远程 MCP 服务器暴露 docs/read/act/send_feedback 四个工具
- 提供 Claude Code、Gemini CLI 插件与跨客户端的 agent skills 安装命令
- 自托管机制：密钥存于 attested 硬件 enclave，支持导出私钥
- agent 为确定性 TypeScript（circuit:sdk），同输入产生同订单

## 适用场景

- 把 Circuit 交易接入 Claude Code/Cursor 等 MCP 客户端
- 在模拟盘和回测中测试交易策略
- 为 AI 助手安装交易操作的结构化技能指令

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L9: Circuit is a self-custodial trading platform for AI assistants and deterministic TypeScript agents. Connect an assis
> L11: This repository is the open-source home for Circuit's MCP manifests (`server.json`, `smithery.yaml`, `.mcp.json`), 
> L38: Connect any MCP client to **`https://api.circuit.org/mcp`** (Streamable HTTP, OAuth 2.1 + PKCE with a 30-day passke

## 星数曲线

```mermaid
xychart-beta
    title "circuitorg/ai 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0e0131c82967` · [字段定义](../../DATASET.md)*
