# xlnfinance/xln

⭐ 101 · TypeScript · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/xlnfinance/xln) · [官网](https://xln.finance) · 个人维护

**面向金融机构的链下账户证明与净结算 L2 协议**

以 Jurisdiction/Entity/Account（J/E/A）三层结构复刻现有金融账户体系，将账户状态变为可复制、可验证的确定性状态机；支付与兑换在链下本地更新，管辖区链负责注册、抵押、结算与争议。双向账户绑定（RCPAN）结合授信、抵押与可编程条件，链下签名为 EOA 或递归 ERC-1271。以 TypeScript 引擎（core/runtime.ts 为公共门面）与 Solidity 合约实现，测试网部署于 Sepolia、Tron Nile 与 Tempo。附独立可审计的钱包派生模块 BrainVault。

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

- J/E/A 三层确定性状态机：Runtime 单写入者、WAL 先于外部副作用提交
- 链下签名的双边账户协议，管辖链强制抵押、结算与争议
- 独立可打包审计的 memory-hard 钱包派生模块 BrainVault
- 自建 XLN-1000 就绪度评分工具（当前 229.5/1000）

## 适用场景

- 为 EVM 及 CBDC 管辖区建立可证明的机构间双边账户网络
- 在链下完成支付与兑换、由链上强制结算与争议
- 审计者按规范级联路径审查共识与结算实现

## 场景标签

 · 领域:金融科技/区块链基础设施

## 证据(README 行号)

> L35: ├── core/                         # Canonical TypeScript engine & node infrastructure
> L54: - `ethereum-sepolia` (`chainId: 11155111`) · `tron-nile` (`chainId: 3448148188`)

## 星数曲线

```mermaid
xychart-beta
    title "xlnfinance/xln 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-12-10", "2026-12-12"]
    y-axis "stars" 100 --> 103
    line [102, 101, 101]
```

2026-11-13 102 → 2026-12-12 101（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `f0e1fefbcea2` · [字段定义](../../DATASET.md)*
