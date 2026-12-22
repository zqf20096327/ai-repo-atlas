# AbgarSim/sieve-aml

⭐ 24 · Java · MIT · 推送 2026-12-20 · [GitHub](https://github.com/AbgarSim/sieve-aml) · [官网](https://sieveaml.org) · 个人维护

**面向合规团队的制裁与 AML 筛查工具，每晚重建官方名单**

Sieve 从 311 个官方来源抓取制裁、出口管制、除名、通缉与 PEP 名单，将其统一为带关系与来源溯源的实体模型，用于对姓名、加密钱包、客户与支付报文进行筛查。以 CLI、两个 REST 服务器、供 AI 助手使用的 MCP 服务器和公共网站 sieveaml.org 运行，每晚从名单重建；筛查阈值与准确度测量在仓库内公开，Spring 服务器上的每次筛查记录进哈希链审计轨迹。需 Java 21 与 Maven 3.9，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 311 个官方来源抓取名单，统一为带来源溯源的实体模型
- 支持姓名、加密钱包、客户文件与 ISO 20022/SWIFT 支付报文筛查
- 提供 CLI、REST 服务器、MCP 服务器与公共网站四种运行形态
- 每次筛查存入哈希链审计轨迹，阈值与准确度在仓库内公开

## 适用场景

- 对新客户做 KYC 入网筛查并留存筛查记录
- 检查支付报文中的各方与银行是否命中名单
- 在 AI 助手中通过 MCP 查询制裁名单数据
- 每晚批量下载名单数据用于内部合规系统

## 场景标签

 · 领域:金融合规/AML 筛查

## 证据(README 行号)

> L27: Sieve fetches sanctions, export-control, debarment, wanted-person and politically exposed person (PEP) lists from 3
> L34: - **Free to run anywhere.** In memory for speed, on PostgreSQL as a system of record, in a browser on the published
> L73: - **Screen**: a typo-tolerant search of every record by name or wallet address with date of birth, country, identif

## 星数曲线

```mermaid
xychart-beta
    title "AbgarSim/sieve-aml 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22"]
    y-axis "stars" 15 --> 25
    line [16, 19, 20, 23, 24, 24]
```

2026-12-13 16 → 2026-12-22 24（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `89ad2a2037b5` · [字段定义](../../DATASET.md)*
