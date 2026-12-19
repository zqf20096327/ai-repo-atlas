# bbossgroups/bboss-elastic-tran

⭐ 27 · Java · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/bbossgroups/bboss-elastic-tran) · [官网](http://www.bbossgroups.com) · 组织维护 · 中文 README

**给 Java 开发者的数据采集 ETL 与流批一体化处理工具**

bboss-datatran 是 Java 语言开发的数据采集同步 ETL 工具，提供数据采集、清洗转换、数据入库与指标统计计算的流批一体化处理，同时是兼容 Elasticsearch 1.x–9.x 的 Java rest orm 客户端，兼容 Spring Boot 1.x/2.x/3.x。作业可独立运行或嵌入 Java 应用，提供作业控制与监控 API（启动/暂停/继续/停止）；内置 jobflow 工作流编排引擎，可将数据作业、业务任务及多模态多智能体大模型推理任务编排为有向循环图统一调度。源码经 gradle 构建，通过 Maven 引入使用。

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

- 兼容 Elasticsearch 1.x–9.x 的 Java rest orm 客户端
- 流批一体化：采集、清洗转换、入库与指标统计计算
- 作业控制/监控 API，支持启动、暂停、继续、停止
- jobflow 有向循环图编排，含多智能体协同与周期调度

## 适用场景

- 将数据库等数据源的数据采集同步到 Elasticsearch
- 开发定制化的 ETL 作业管理与监控工具
- 对采集数据进行时间窗口维度的指标统计计算
- 用 jobflow 编排数据作业与多智能体大模型推理任务

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6: bboss-datatran由 bboss 开源的数据采集同步ETL工具，提供数据采集、数据清洗转换处理和数据入库以及数据指标统计计算流批一体化处理功能。
> L67: jobflow 提供通用轻量级、高性能流程、有限循环图编排模型，可将各种各样、不同类型的任务编排成工作流和有向循环图，进行统一调度执行，譬如数据采集作业任务、流批处理作业任务、业务办理任务、充值缴费任务以及多模态多智能体大模型推理
> L73: - 基于有向循环图的智能体协同、自主规划、迭代执行、结果评估和优化机制；可灵活设置最大循环次数，避免流程陷入无限循环

## 星数曲线

```mermaid
xychart-beta
    title "bbossgroups/bboss-elastic-tran 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-20 27 → 2026-12-19 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `43a0fb747a32` · [字段定义](../../DATASET.md)*
