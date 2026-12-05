# BlockRunAI/blockrun-mcp

⭐ 393 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/BlockRunAI/blockrun-mcp) · [官网](https://www.npmjs.com/package/@blockrun/mcp) · 组织维护

**给 AI agent 提供实时数据与 Polymarket 交易的 MCP 服务器**

开源 Model Context Protocol 服务器，为 Claude 及任何 MCP 兼容 agent 提供 21 个工具：93 个 LLM 调用、图像与视频生成、实时网页与新闻搜索、40 条链的链上查询、加密市场数据以及 Polymarket 实盘下单。按次付费：钱包模式以自托管 USDC 钱包签名经 x402 协议结算，账户模式使用 API key 走 api.blockrun.ai 扣减充值额度。支持 BLOCKRUN_CONFIRM_SPEND 付费确认与预算上限，MIT 许可。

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

- 21 个工具覆盖数据读取与真实交易（Polymarket 下单，需确认门控）
- 两种付费通道：x402 钱包签名结算或 API key 账户额度
- human-in-the-loop 付费确认（MCP elicitation）与 BLOCKRUN_BUDGET_LIMIT 预算上限
- 列出 9 个 MCP 客户端的安装配置与花费对话框支持情况

## 适用场景

- 让 agent 查询实时行情、新闻与链上数据
- 在确认门控下让 agent 读取赔率并下 Polymarket 单
- 团队通过 API key 与账户额度为多个 agent 统一付费

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L42: > **BlockRun MCP** is an open-source Model Context Protocol server that gives Claude — and any MCP-compatible agent
> L7:  BlockRun MCP gives your agent 21 tools — markets, research, web search, images, video, on-chain data, and live Poly

## 星数曲线

```mermaid
xychart-beta
    title "BlockRunAI/blockrun-mcp 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-23", "2026-11-30", "2026-12-05"]
    y-axis "stars" 388 --> 394
    line [391, 392, 389, 390, 391, 392, 393]
```

2026-11-02 391 → 2026-12-05 393（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `683f0fe4dda8` · [字段定义](../../DATASET.md)*
