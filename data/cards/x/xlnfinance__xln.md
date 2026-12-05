# xlnfinance/xln

⭐ 102 · TypeScript · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/xlnfinance/xln) · [官网](https://xln.finance) · 个人维护

**面向 EVM 与 CBDC 辖区的信贷+抵押净额结算 L2 协议**

xln（Cross-Local Network）提出 J/E/A（辖区/实体/双边账户）结构，将既有金融账户状态变为可复制、可验证，账户义务在可编程 J-machine 上签名并可争议；RCPAN 模型将授信、抵押与可编程条件合并于单一账户模型。架构为确定性状态机：Runtime 单一写入方并持有 WAL 提交，Entity、Account、Jurisdiction 分层路由与执行。仓库含 TypeScript core 与 Rust rscore，另有独立可打包的 BrainVault 钱包派生模块。许可证 AGPL-3.0，描述标注为 0.1 DRAFT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- J/E/A 账户结构与 RCPAN 信贷+抵押账户模型
- 确定性状态机架构：Runtime 单写入方 + WAL 提交边界
- BrainVault：memory-hard 钱包派生独立模块，含冻结字节规范、向量与 CLI
- TypeScript core 与 Rust rscore 双实现，Solidity 合约测试

## 适用场景

- 在链下通道中运行双边账户的支付与互换
- 为 EVM 及未来 CBDC 辖区做净额结算与争议证明
- 审计者按 Canonical cascade 路径审阅共识与提交代码

## 场景标签

 · 领域:区块链/金融基础设施

## 证据(README 行号)

> L5: xln starts with the structure of existing finance: Jurisdictions, Entities and
> L35: ├── core/             deterministic Runtime, Entity, Account, and boundaries
> L36: ├── rscore/           Rust implementation of the canonical financial machines

## 星数曲线

```mermaid
xychart-beta
    title "xlnfinance/xln 星数(近 2 点)"
    x-axis ["2026-11-02", "2026-12-05"]
    y-axis "stars" 101 --> 103
    line [102, 102]
```

2026-11-02 102 → 2026-12-05 102（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 low · 依据 README sha `5784cd560bba` · [字段定义](../../DATASET.md)*
