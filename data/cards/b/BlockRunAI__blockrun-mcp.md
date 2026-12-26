# BlockRunAI/blockrun-mcp

⭐ 392 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/BlockRunAI/blockrun-mcp) · [官网](https://www.npmjs.com/package/@blockrun/mcp) · 组织维护

**面向 AI agent 的 21 工具 MCP 服务器：实时数据与 Polymarket 交易，按次计费**

开源（MIT）的 Model Context Protocol 服务器，为 Claude 及任何 MCP 兼容 agent 提供 21 个工具：LLM 调用、图像与视频生成、预测市场数据、网页与新闻搜索、40 条链上数据查询，以及在 Polymarket 下真实 USDC 结算的赌注。支持两种付费方式：x402 协议的自托管钱包按次结算（Solana/Base/Arc），或 BlockRun API key 走 api.blockrun.ai 的账户额度（卡/电汇充值）。提供人工确认付费阈值（BLOCKRUN_CONFIRM_SPEND）与预算上限（BLOCKRUN_BUDGET_LIMIT）机制。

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

- 21 个工具：数据读取与真实交易（Polymarket CLOB，confirm-gated）
- 钱包签名即认证的 x402 按次付费，无需账户与信用卡
- API key 模式走 api.blockrun.ai，按用量扣账户额度
- MCP Apps 生成式 UI（Claude Desktop/Cursor/VS Code 下显示订单卡片与钱包面板）

## 适用场景

- 让 agent 查询实时加密行情、链上数据与新闻后自动决策
- 在 Polymarket 上读取赔率并经确认后由 agent 下单
- 团队通过 API key + 卡片充值给多个 agent 统一供给数据服务
- 用阈值确认机制控制 agent 的付费调用支出

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L42: > **BlockRun MCP** is an open-source Model Context Protocol server that gives Claude — and any MCP-compatible agent
> L26: MCP
> L7:  BlockRun MCP gives your agent 21 tools — markets, research, web search, images, video, on-chain data, and live Poly

## 星数曲线

```mermaid
xychart-beta
    title "BlockRunAI/blockrun-mcp 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-05", "2026-12-16", "2026-12-21", "2026-12-25", "2026-12-26"]
    y-axis "stars" 390 --> 394
    line [391, 392, 393, 392, 393, 392, 392]
```

2026-11-27 391 → 2026-12-26 392（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `25d6faf05423` · [字段定义](../../DATASET.md)*
