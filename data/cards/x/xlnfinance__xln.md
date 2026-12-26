# xlnfinance/xln

⭐ 101 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/xlnfinance/xln) · [官网](https://xln.finance) · 组织维护

**面向 EVM 与 CBDC 辖区的信用+抵押净账 L2 支付网络**

xln（Cross-Local Network）是一个链下账户网络：两方通过签署共享账户的更新进行支付、资产交换或借贷，自行设定信用额度与锁定抵押品；hub 可跨多个账户路由支付，每对账户维护各自的签名状态，争议可提交结算链处理。合约侧包含 EntityRegistry、Depository、ClauseEvaluator 等入口，支持 ERC-20/721/1155 资产，并含 TRON 构建目标。仓库以 bun 管理依赖，前端钱包运行于 /ui/，当前为 DRAFT 阶段，主网工作由 release blockers 跟踪。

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

- 双方签署共享账户状态更新，支持信用额度与抵押品设定
- hub 跨账户路由支付，路径查找生成候选路由
- 争议可提交结算链，合约含 EntityRegistry/Depository/Court 等组件
- 支持 ERC-20、ERC-721、ERC-1155 资产与 TRON 独立构建

## 适用场景

- 在链下账户间进行支付与资产交换
- 通过 hub 路由跨多账户的付款
- 在 EVM 与 TRON 环境部署净账结算合约

## 场景标签

 · 领域:区块链/支付基础设施

## 证据(README 行号)

> L1: # xln — Cross-Local Network
> L3: Two parties can pay, swap assets or lend by signing updates to a shared
> L42: |EntityRegistry|Registers entities, boards and governance shares|HankoVerifier verifies signatures|

## 星数曲线

```mermaid
xychart-beta
    title "xlnfinance/xln 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-26"]
    y-axis "stars" 100 --> 103
    line [102, 101, 101]
```

2026-11-27 102 → 2026-12-26 101（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 low · 依据 README sha `9ae57e90c978` · [字段定义](../../DATASET.md)*
