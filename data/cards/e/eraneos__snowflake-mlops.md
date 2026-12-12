# eraneos/snowflake-mlops

⭐ 36 · Python · Apache-2.0 · 推送 2026-11-24 · [GitHub](https://github.com/eraneos/snowflake-mlops) · [官网](https://eraneos.github.io/snowflake-mlops/) · 组织维护

**Snowflake 原生端到端 MLOps 参考工程，面向工程团队**

开源参考单体仓库，演示在 Snowflake 上的端到端 MLOps：以 hub-spoke 布局（中心平台基础设施加团队自有项目分支）串联 Feature Store、Model Registry、Tasks DAG 训练与推理编排及任务可观测性（TASK_HISTORY、Account Usage），设计默认采用 Snowflake 原生原语。全部功能通过一个物流场景的合成数据示例（PUDO 容量预测）展示，克隆后可在无真实数据源情况下端到端运行。前提是 Snowflake 账号、Python 3.10 与 uv 包管理器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- hub-spoke 布局组织多团队 MLOps 平台与项目
- 串联 Snowflake Feature Store、Model Registry 与 Tasks DAG
- 合成数据示例可在全新克隆上端到端运行
- 各组件独立锁定并通过 Makefile 部署运行

## 适用场景

- 参考该仓库在 Snowflake 上搭建多团队 MLOps 平台
- 按文档教程完成 bootstrap、部署、训练、推理流程
- 为生产采用设计 hub-spoke 环境与权限结构

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L14: An open-source reference monorepo for end-to-end MLOps on Snowflake. The repo serves two complementary purposes:
> L16: 1. **Show what end-to-end MLOps on Snowflake can look like for a realistic, multi-team setup.** Existing Snowflake 
> L18: 2. **Showcase the breadth of Snowflake-native MLOps primitives and how they interact.** The repo exercises the Snow

## 星数曲线

```mermaid
xychart-beta
    title "eraneos/snowflake-mlops 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-11-13 36 → 2026-12-12 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `edb2af97e675` · [字段定义](../../DATASET.md)*
