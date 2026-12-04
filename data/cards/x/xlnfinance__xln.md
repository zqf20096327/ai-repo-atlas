# xlnfinance/xln

⭐ 102 · TypeScript · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/xlnfinance/xln) · [官网](https://xln.finance) · 组织维护

**给金融机构账户做可证明、可验证的 L2 结算网络**

xln（Cross-Local Network）是一个基于 J/E/A（管辖区/实体/双边账户）模型的 Layer2 结算网络，将既有金融账户的状态复制并验证，账户义务在可编程 J-machine 上签名并可争议；RCPAN 模型把授信、抵押与可编程条件合并到统一账户模型中。仓库提供 Rust 实现与 TypeScript 核心、独立可打包的 BrainVault 钱包派生模块，以及审计阅读路径与发布验证流程。README 标注 0.1 草稿状态，主网上线有明确验收门槛。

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

- J/E/A 模型：账户状态可复制、义务可签名与争议
- 确定性状态机架构：Runtime/Entity/Account/Jurisdiction 分层
- BrainVault 独立内存困难钱包派生模块，可单独安装审计
- 提供审计阅读路径与 E2E/Solidity 测试命令

## 适用场景

- 在 EVM 及未来 CBDC 管辖区构建可证明的链下结算网络
- 审计支付通道与抵押清算的核心状态机实现
- 独立部署 BrainVault 做钱包密钥派生

## 场景标签

 · 领域:金融科技/区块链基础设施

## 证据(README 行号)

> L8: The Reserve-Credit Provable Account Network (RCPAN) combines chosen credit,
> L151: AGPL-3.0 · xln.finance

## 星数曲线

```mermaid
xychart-beta
    title "xlnfinance/xln 星数(近 2 点)"
    x-axis ["2026-11-01", "2026-12-04"]
    y-axis "stars" 101 --> 103
    line [102, 102]
```

2026-11-01 102 → 2026-12-04 102（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `6d1618c7386d` · [字段定义](../../DATASET.md)*
