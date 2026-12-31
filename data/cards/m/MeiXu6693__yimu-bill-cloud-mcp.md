# MeiXu6693/yimu-bill-cloud-mcp

⭐ 3 · JavaScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/MeiXu6693/yimu-bill-cloud-mcp) · 个人维护 · 中文 README

**一木记账云端 MCP 服务：让 AI Agent 记账、查询与对账**

把一木记账网页版 API 封装成 11 个语义化 MCP 工具的 Node.js 服务，供 AI Agent 通过 MCP 协议调用：写入账单/转账、查询流水/预算/持仓/统计、自动校正余额、扫码或 JWT 登录。实现本地快照增量同步以规避云端全量接口限流，写入后逐条回读确认并自动重试瞬时失败。要求 Node.js ≥22，通过 git clone 与 npm 安装，可在 Claude Desktop 等 MCP 客户端注册；非官方项目，接口变更可能失效，明确不支持预算写入与理财现价等能力。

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

- 11 个语义化工具：bill_add/bills_add/bill_update/bill_delete/transfer_add 与查询统计类
- 本地快照增量同步规避官方全量接口限流，余额按确认落库账单校正
- 扫码登录（login_start/login_poll）或 YIMU_TOKEN 环境变量两种登录方式
- npm test 用本地 mock API，不连真实账号

## 适用场景

- 让接入 MCP 的 AI Agent 代我记一笔账或批量导入账单
- 用自然语言查本月收支、预算与账户余额
- 给一木记账做转账、退款、改单等日常对账操作

## 场景标签

`数据分析` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6: 一木记账（yimubill.com）云端 MCP：把网页版 API 封装成 **11 个语义化工具**，供 AI Agent 记账、查询与对账。
> L13: > 这是 MCP 协议层；DSH 宿主侧的扫码登录插件见 `MeiXu6693/dsh-yimu-bill`。
> L66: ### 作为 MCP 服务注册（Claude Desktop、其他 MCP 客户端）

## 星数曲线

```mermaid
xychart-beta
    title "MeiXu6693/yimu-bill-cloud-mcp 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a1ee18b93872` · [字段定义](../../DATASET.md)*
