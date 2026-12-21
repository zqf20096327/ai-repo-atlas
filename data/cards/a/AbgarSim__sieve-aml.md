# AbgarSim/sieve-aml

⭐ 24 · Java · MIT · 推送 2026-12-20 · [GitHub](https://github.com/AbgarSim/sieve-aml) · [官网](https://sieveaml.org) · 个人维护

**为合规团队提供基于官方名单的开源制裁与 AML 筛查工具**

每日夜间从 117 个官方来源抓取制裁、出口管制、剥夺资格、通缉与 PEP 名单，统一为带关系与来源的实体模型，用于对姓名、加密钱包、客户与支付报文做筛查。以 CLI、两个 REST 服务、面向 AI 助手的 MCP 服务器和公开站点 sieveaml.org 四种形态运行；Spring 服务端筛查记录存入哈希链审计留痕，匹配引擎、阈值与实测精度随仓库公开。MIT 许可，可用内存或 PostgreSQL 存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 117 个官方名单来源，夜间重建统一实体模型
- 筛查覆盖姓名、钱包地址、客户入职与 ISO 20022 / SWIFT MT103 支付报文
- 筛查记录哈希链审计留痕，精度可复验
- 提供 MCP 服务器供 AI 助手接入

## 适用场景

- 客户入职时按证件照片与钱包批量筛查官方名单
- 对支付报文中的当事方与银行做合规筛查
- 客户名单的每日复筛与审计追溯
- 在 AI 助手中通过 MCP 查询筛查结果

## 场景标签

 · 领域:金融合规/制裁与反洗钱筛查

## 证据(README 行号)

> L27: Sieve fetches sanctions, export-control, debarment, wanted-person and politically exposed person (PEP) lists from 1
> L34: - **Free to run anywhere.** In memory for speed, on PostgreSQL as a system of record, in a browser on the published
> L73: - **Screen**: a typo-tolerant search of every record by name or wallet address with date of birth, country, identif

## 星数曲线

```mermaid
xychart-beta
    title "AbgarSim/sieve-aml 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21"]
    y-axis "stars" 15 --> 25
    line [16, 19, 20, 23, 24, 24]
```

2026-12-13 16 → 2026-12-21 24（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a9cd8ba7ca76` · [字段定义](../../DATASET.md)*
