# MarkPhamm/skytrax_reviews

⭐ 14 · HTML · MIT · 推送 2026-11-22 · [GitHub](https://github.com/MarkPhamm/skytrax_reviews) · [官网](https://markphamm.github.io/skytrax_reviews/#1) · 组织维护

**面向数据分析场景的 Skytrax 航空评论 ELT 数据平台**

由多个子仓库组成的伞形项目：用 Python/BeautifulSoup 抓取 AirlineQuality.com 的四类历史评论（约 16 万行），经 S3 分区暂存后以 COPY INTO 装载入 Snowflake，dbt 构建金贝尔星型模型（维度表+增量事实表），Terraform 管理 AWS 与 Snowflake 资源，GitHub Actions 承载 slim CI/CD 与 OIDC 免密认证，最终以 Mode 仪表盘输出各航司 KPI。README 说明源站已永久关闭，数据为可重放的历史存档；评论为自报数据，KPI 仅具方向性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Airflow Datasets 事件驱动的三段 DAG 编排（抓取→清洗→装载）
- dbt 金牌层星型模型：fct_review 增量合并 + 5 张维度表
- PII 标签掩码与 Terraform RBAC 分层访问控制
- GitHub Actions slim CI（state:modified+）与 CloudFront 托管 dbt docs

## 适用场景

- 复现一套 S3→Snowflake→dbt→BI 的完整 ELT 教学参考架构
- 分析航空评论的行业基准与单航司满意度驱动因素
- 学习 Terraform 管理数据仓库 RBAC 与云资源的项目模板

## 场景标签

`数据分析` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: End-to-end airline review analytics: scrape AirlineQuality.com → stage on S3 → load Snowflake → dbt star schema (med
> L70: |Extract|Python 3.12, BeautifulSoup, pandas|No public API — custom scrape of AirlineQuality.com (site now permanent

## 星数曲线

```mermaid
xychart-beta
    title "MarkPhamm/skytrax_reviews 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-02 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 low · 依据 README sha `77fe59da583f` · [字段定义](../../DATASET.md)*
