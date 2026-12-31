# Hebbian-Robotics/pareto

⭐ 13 · Rust · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/Hebbian-Robotics/pareto) · 组织维护

**机器人演示数据质量策展工具：索引、检索并导出训练子集**

面向机器人团队的 LeRobot 数据集质量策展系统（社区版，可自托管）。上传 LeRobot 数据集后，Pareto 计算一致性指标并定位异常片段、用 HDBSCAN 聚类行为、检测近重复并探查条件覆盖、支持按文本检索片段级证据帧，最终导出可直接用于 VLA 训练的新数据集。核心为 Rust CLI 与 axum HTTP API，帧嵌入由外部 SigLIP 2 服务提供，服务器模式需 Postgres 与 Temporal。多租户隔离尚在建设期，互不信任的浏览器用户需分开部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一致性指标排序与片段内异常定位
- HDBSCAN 行为聚类与近重复/条件覆盖检测
- 文本查询返回排序片段及匹配帧证据
- 导出训练就绪的 LeRobot 数据子集

## 适用场景

- 从大量演示中筛选进入下一轮训练的片段
- 排查数据采集行为漂移与异常
- 按语义检索并核对多机位证据帧
- 将 rollout 失败与训练数据对比做诊断

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L16: Pareto helps teams find their best training samples and evaluate data
> L30: core indexing, analysis, search, API, and UI so robotics teams can inspect the
> L161: - **The HTTP API is the product surface.** axum + OpenAPI 3.1 (`/openapi.json`);

## 星数曲线

```mermaid
xychart-beta
    title "Hebbian-Robotics/pareto 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-01 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `bcbba4d6075f` · [字段定义](../../DATASET.md)*
