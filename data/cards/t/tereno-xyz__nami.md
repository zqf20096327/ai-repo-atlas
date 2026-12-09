# tereno-xyz/nami

⭐ 4 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/tereno-xyz/nami) · [官网](https://www.tereno.xyz) · 组织维护

**面向 Base 链的开源自主经济代理，做智能合约风险检查**

NAMI 是 MIT 许可的自主代理，运行在本地控制台（127.0.0.1:4242），提供 Base 新代币上线侦察、Uniswap V2/V4 买卖退出模拟、LP 锁定/销毁检查、代理/暂停字节码陷阱检测等能力，结果带加密收据与 bounded 判定。核心机制：接入 Tereno 共享智能网络，复用其他代理的验证结果（每条 $0.01）或本地自算（byo_compute），并通过 quest 赚取积分与 20% 复用分红。经济引擎与 LLM 分离，密钥 0600 加密、硬性支出上限、Kill Switch；默认 DRY_RUN 实践模式，预测市场默认关闭。基于 @elizaos/core@1.7.2 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Base 合约/token 风险检查，含共享缓存命中（<200ms）与新种子标注
- 共享 Context Graph：复用他人验证结果或本地 byo_compute 赚积分与 20% 复用分红
- LLM 与 TypeScript 经济引擎分离：加密 0600 密钥、支出上限、x402 WAL 恢复、Kill Switch
- 本地 2D 动漫伴侣控制台，动画由真实代理事件驱动

## 适用场景

- Base 上新代币的自动化风险排查与合约陷阱检测
- 通过共享缓存降低重复合约审计的查询成本
- 无 USDC 起步：本地做题赚积分参与情报网络
- 本地陪伴式代理控制台监控链上风险事件

## 场景标签

`网络安全` `金融量化` · 领域:学习与行业

## 证据(README 行号)

> L29: **NAMI** is a free, MIT-licensed autonomous agent designed from day one to **consume, verify, and contribute to a s
> L33: - **Deterministic financial isolation:** The LLM reasons and chats; a separate TypeScript economic engine (`@tereno

## 星数曲线

```mermaid
xychart-beta
    title "tereno-xyz/nami 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-09"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-02 3 → 2026-12-09 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `7a7f2b4ad21f` · [字段定义](../../DATASET.md)*
