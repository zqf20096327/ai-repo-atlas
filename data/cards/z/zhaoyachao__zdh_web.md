# zhaoyachao/zdh_web

⭐ 536 · HTML · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/zhaoyachao/zdh_web) · 个人维护 · 中文 README

**大数据采集调度可视化管理平台，降低数据开发门槛**

zdh 系列服务的 Web 管理端，提供可视化配置界面，覆盖数据采集、ETL 任务配置、调度、权限、审批流、数仓、mock 服务等模块。数据 ETL 处理由配套的 zdh_spark（基于 Spark）与 zdh_flinkx（基于 Flink SQL）独立仓库完成，二者均必须依赖本平台。平台提供拖拽式配置、任务依赖调度、质量检测与客户管理（标签圈人、营销触达）。运行前需自装 MySQL8 与 Redis，仅支持 JDK 1.8。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拖拽式配置数据采集与多源 ETL（hdfs/hive/jdbc/http/kafka/mongodb 等数据源）
- 自带调度工具，支持定时、时间序列任务与调度依赖
- 配套 zdh_spark/zdh_flinkx 引擎执行 ETL，本平台为前端配置端
- 包含客户管理模块：离线圈人、id_mapping、短信邮件触达

## 适用场景

- 从多种数据源拉取数据并转存到其他数据源
- 通过界面配置离线与实时数据同步任务
- 构建客户标签与营销触达的经营体系
- 统一管理权限、审批流等企业内部流程

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L93:  zdh_web: zdh系列项目web管理端,提供可视化配置,比如ETL,调度,mock服务,权限管理,数仓模块等
> L153:  zdh 主要的作用 是从hdfs,hive,jdbc,http-json接口 等数据源拉取数据,并转存到hdfs,hive,jdbc等其他数据源
> L176:  后端：Springboot+shiro+redis+mybatis

## 星数曲线

```mermaid
xychart-beta
    title "zhaoyachao/zdh_web 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-30", "2026-12-31"]
    y-axis "stars" 533 --> 537
    line [536, 534, 535, 536, 536]
```

2026-12-14 536 → 2026-12-31 536（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `8a443f825cdb` · [字段定义](../../DATASET.md)*
