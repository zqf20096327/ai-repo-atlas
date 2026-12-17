# BlockRunAI/blockrun-mcp

⭐ 392 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/BlockRunAI/blockrun-mcp) · [官网](https://www.npmjs.com/package/@blockrun/mcp) · 组织维护

**为 AI agent 提供实时数据与交易工具的 MCP 服务器**

开源的 Model Context Protocol 服务器，为 Claude 及其他 MCP 兼容 agent 提供 21 个工具：LLM 调用、图像/视频生成、网络与新闻搜索、40 条链上的链上数据查询、预测市场数据及 Polymarket 实盘下单。按次计费，支持两种支付方式：自托管钱包以 USDC 经 x402 协议链上结算，或经 api.blockrun.ai 使用卡/电汇充值的账户额度。提供消费确认阈值（BLOCKRUN_CONFIRM_SPEND）与预算上限（BLOCKRUN_BUDGET_LIMIT）。通过 npx 安装，MIT 许可。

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

- 21 个工具：搜索、93 个 LLM、媒体生成、链上数据、Polymarket 交易
- 钱包签名即认证，x402 协议按次 USDC 结算，无需订阅
- 付费调用前人工确认对话框与预算上限
- 在 Claude Desktop、Cursor、VS Code 等客户端支持 Generative UI

## 适用场景

- 让 agent 查询实时行情、新闻与链上数据
- 在 Claude Code 内读取 Polymarket 赔率并下单
- 团队通过账户 key 与额度面板管理 agent 数据支出
- 为每个数据源免除逐家注册 API key 的流程

## 场景标签

 · 领域:AI 基础设施/Agent 数据接入

## 证据(README 行号)

> L42: > **BlockRun MCP** is an open-source Model Context Protocol server that gives Claude — and any MCP-compatible agent
> L44: You pay per call, and you choose how. **Wallet mode** authenticates with a signature and settles each call in USDC 
> L7:  BlockRun MCP gives your agent 21 tools — markets, research, web search, images, video, on-chain data, and live Poly

## 星数曲线

```mermaid
xychart-beta
    title "BlockRunAI/blockrun-mcp 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-23", "2026-11-30", "2026-12-05", "2026-12-16", "2026-12-17"]
    y-axis "stars" 389 --> 394
    line [390, 391, 392, 393, 392, 392]
```

2026-11-18 390 → 2026-12-17 392（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `33db0f442440` · [字段定义](../../DATASET.md)*
