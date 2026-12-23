# bitcoinaustria/kassiber

⭐ 16 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/bitcoinaustria/kassiber) · [官网](https://kassiber.app) · 组织维护

**本地优先的 Bitcoin 记账与税务报告工具**

面向个人、企业和协会的本地优先 Bitcoin 记账工具：导入或同步钱包与交易所交易（watch-only，不签名不广播），支持转账审核、凭证附件与隔离，生成持仓、税务与资金来源报告。内置自有税务引擎，覆盖奥地利规则并为多国提供预览规则。单个 Rust 二进制同时服务桌面应用、CLI 与 MCP server，提供可选 AI 助手（本地或经授权的远程提供商）。Alpha 阶段，README 提醒勿单独作为申报依据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- watch-only 模式支持 Bitcoin/Lightning/Liquid 及交易所只读 API 同步
- 本地税务引擎含奥地利 Alt/Neu 规则与 E 1kv 导出
- 一个 kassiber 二进制提供桌面、CLI 与 MCP server
- 加密备份与可选 SQLCipher 数据库加密

## 适用场景

- 本地整理多年 Bitcoin 交易记录并生成税务报告
- 为审计准备资金来源证明材料
- 离线管理账本并跨设备迁移加密备份

## 场景标签

 · 领域:金融/记账工具

## 证据(README 行号)

> L3: Local-first Bitcoin accounting for individuals, businesses, and associations.
> L28: - An optional AI assistant using local or explicitly authorized remote providers.

## 星数曲线

```mermaid
xychart-beta
    title "bitcoinaustria/kassiber 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-21", "2026-12-23"]
    y-axis "stars" 12 --> 17
    line [13, 14, 15, 16, 16]
```

2026-12-10 13 → 2026-12-23 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `6bb17fe10c87` · [字段定义](../../DATASET.md)*
