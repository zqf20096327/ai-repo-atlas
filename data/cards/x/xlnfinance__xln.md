# xlnfinance/xln

⭐ 101 · TypeScript · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/xlnfinance/xln) · [官网](https://xln.finance) · 组织维护

**面向 EVM 与 CBDC 辖区的链下净额结算账户 L2 支付协议**

xln（Cross-Local Network）是一个支付/清算层协议：两方通过签署共享账户的状态更新完成付款、资产交换或借贷，双方自行设定信用额度与抵押品数量；hub 可跨多个账户路由支付，每对账户保留各自的签名状态，争议可提交结算链处理。合约架构包含 EntityRegistry、Depository、ClauseEvaluator 等入口，支持 ERC-20/721/1155 资产，并有 TRON 构建分支。开发基于 bun 与 Hardhat，React 与 Svelte 双钱包前端共享同一 TypeScript 运行时。README 标注为 DRAFT，主网工作仍在进行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 双边账户通过签名状态更新实现付款、交换与借贷
- hub 跨账户路由支付，路径寻找提供候选路由
- 支持 ERC-20/ERC-721/ERC-1155 资产托管，含 TRON 构建
- 争议可提交结算链，合约字节码有 24 KiB/500 bytes 尺寸约束

## 适用场景

- 两方之间建立信用与抵押相结合的链下支付账户
- 通过 hub 跨多账户路由支付
- 在 EVM 链上进行链下状态争议与结算

## 场景标签

 · 领域:区块链/支付与清算

## 证据(README 行号)

> L3: Two parties can pay, swap assets or lend by signing updates to a shared
> L40: |Entry point|Responsibility|Linked libraries|

## 星数曲线

```mermaid
xychart-beta
    title "xlnfinance/xln 星数(近 3 点)"
    x-axis ["2026-11-18", "2026-12-10", "2026-12-17"]
    y-axis "stars" 100 --> 103
    line [102, 101, 101]
```

2026-11-18 102 → 2026-12-17 101（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 low · 依据 README sha `18d098edc66b` · [字段定义](../../DATASET.md)*
