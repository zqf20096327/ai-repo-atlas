# BlockRunAI/blockrun-mcp

⭐ 392 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/BlockRunAI/blockrun-mcp) · [官网](https://www.npmjs.com/package/@blockrun/mcp) · 组织维护

**为 AI agent 提供实时数据与 Polymarket 交易的付费 MCP 服务器**

开源的 Model Context Protocol 服务器，为 Claude 及其他 MCP 兼容客户端提供 19 个工具：LLM 调用、图像/视频生成、实时网页与新闻搜索、40 条链上数据查询、加密行情，以及 Polymarket 实盘下单。支付走两条通道：x402 协议的 USDC 自托管钱包按次结算，或经 api.blockrun.ai 的账户 API key（卡/电汇充值）。带支出确认门槛（BLOCKRUN_CONFIRM_SPEND）与预算上限变量，MIT 许可，经 npm 分发。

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

- 19 个工具：搜索、研究、行情、加密货币、链上数据、Polymarket 交易
- 双支付通道：x402 USDC 钱包（免注册）或账户 API key（卡/电汇充值）
- Human-in-the-loop 支出确认与 BLOCKRUN_BUDGET_LIMIT 预算上限
- 免费层工具（free chat、dex、价格、模型列表）零成本

## 适用场景

- 让 Claude 等 agent 实时查询行情与新闻并按次付费
- 从自托管钱包读取 Polymarket 赔率并下单
- 团队通过账户 credit 统一管理 agent 的数据调用支出

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L42: > **BlockRun MCP** is an open-source Model Context Protocol server that gives Claude — and any MCP-compatible agent
> L44: You pay per call, and you choose how. **Wallet mode** authenticates with a signature and settles each call in USDC 
> L127: |Client|Status|Spend dialog|Install|

## 星数曲线

```mermaid
xychart-beta
    title "BlockRunAI/blockrun-mcp 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-23", "2026-11-30", "2026-12-01"]
    y-axis "stars" 388 --> 393
    line [392, 391, 392, 389, 390, 391, 392, 392]
```

2026-10-29 392 → 2026-12-01 392（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `323219808ff9` · [字段定义](../../DATASET.md)*
