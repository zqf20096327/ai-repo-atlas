# duongnq2798/vestiarion

⭐ 20 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/duongnq2798/vestiarion) · [官网](https://www.vestiarion.xyz/) · 组织维护

**小企业账单与支付的 AI 代理：付款前核验并在限额合约内以 USDC 支付**

面向小企业的账单与支付代理：每周期读取全部账目，对应付账款做三单匹配、重复与风险检查后给出支付/排期/暂扣/索要凭证/标记欺诈等决定并附理由；承包商里程碑经证据核验后释放，应收账款生成回款排期与匹配；合规上每周期重筛交易对手并比对 OFAC SDN 名单。模型提议动作，普通代码决定是否放行，重大付款需人批准，支出经钱包部署的支出限额合约执行，所有决定（含拒绝）以 Ed25519 签名写入哈希链账本可离线验证。通过网页应用运行，另提供 npm SDK、CLI 与 Chrome 发票捕获扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型提议、代码守卫（guardrails）与人批准三层决策控制
- 支出限额与托管 Solidity 合约约束资金流出
- 哈希链签名账本，导出后可用 Node.js 独立校验
- 运行于 Arc 主网/测试网，以 Circle USDC 结算

## 适用场景

- 让代理逐张核验并支付供应商账单，超限或可疑账单自动拦截
- 承包商里程碑凭合并的 PR 等证据自动释放付款
- 应收账款排期、到账匹配与逾期提醒
- 审计要求下验证每笔付款决定的签名链条

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Your AI agent for bills and payments, for small businesses: it checks every bill before it is paid, pays in USDC o
> L22: contractor pay, collects receivables and keeps idle cash working. A model proposes each action; ordinary code decid
> L125: |**Payables**|Three-way match (purchase order, goods received, invoice), duplicate and risk checks, then **pay**, 

## 星数曲线

```mermaid
xychart-beta
    title "duongnq2798/vestiarion 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-14", "2026-12-24"]
    y-axis "stars" 14 --> 21
    line [15, 18, 20, 20]
```

2026-12-02 15 → 2026-12-24 20（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `5a13a1c977e6` · [字段定义](../../DATASET.md)*
