# AbgarSim/sieve-aml

⭐ 24 · Java · MIT · 推送 2026-12-19 · [GitHub](https://github.com/AbgarSim/sieve-aml) · [官网](https://sieveaml.org) · 个人维护

**开源制裁与反洗钱名单筛查平台：聚合45个官方名单供合规筛查**

从45个官方发布方抓取制裁、出口管制、除名、通缉与PEP名单，规范化为带关系与出处的统一实体模型，通过CLI、两个REST服务器（Vert.x与Spring Boot）和公开仪表盘筛查姓名。匹配引擎含精确、Jaro-Winkler、Double Metaphone与分词，基于统一转写姓名键。需Java 21+与Maven构建，Spring Boot服务器支持PostgreSQL持久化；发布版本尚未打标签，main分支每日构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 45个名单源，44个每晚自动抓取，含OFAC、UN、EU、World Bank等
- 精确/Jaro-Winkler/Double Metaphone/分词多引擎匹配与跨名单实体解析
- CLI退出码0/1/2适配CI/CD流程
- Vert.x与Spring Boot两种服务器实现，接口一致

## 适用场景

- 金融合规团队对客户姓名做制裁名单筛查
- 定期监控制裁名单的 overnight 变更
- 内部部署REST筛查接口接入业务流程

## 场景标签

 · 领域:金融合规/反洗钱

## 证据(README 行号)

> L8: **Open-source sanctions and risk-data screening platform.** A free, open alternative to commercial watchlist screeni
> L153: - Java 21+

## 星数曲线

```mermaid
xychart-beta
    title "AbgarSim/sieve-aml 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20"]
    y-axis "stars" 15 --> 25
    line [16, 19, 20, 23, 24, 24]
```

2026-12-13 16 → 2026-12-20 24（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 low · 依据 README sha `76ab4c448ffc` · [字段定义](../../DATASET.md)*
