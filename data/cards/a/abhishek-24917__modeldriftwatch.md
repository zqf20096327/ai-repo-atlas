# abhishek-24917/modeldriftwatch

⭐ 3 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/abhishek-24917/modeldriftwatch) · [官网](https://abhishek-24917.github.io/modeldriftwatch/) · 个人维护

**给 MLOps 团队的模型漂移监控服务：区分漂移与性能退化并给出建议**

以常驻服务形式运行（FastAPI API、Postgres 持久化、UI、告警），监控四类信号：数据漂移、预测漂移、概念漂移信号（ADWIN/DDM 流检测器）与基于延迟标签的实测性能退化（bootstrap CI），并输出可解释的推荐（NO_ACTION/MONITOR/INVESTIGATE/COLLECT_LABELS/RETRAIN），无标签时不声称退化。统计基于 NumPy/SciPy 实现，KS p 值与 Evidently 交叉核对；提供 SDK 与 CLI，支持 webhook 告警与 challenger 模型评估。限制包括单进程流管理与报告调度器、默认关闭模型上传。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四类信号分离：数据漂移/预测漂移/概念漂移/实测退化，无标签不宣称退化
- 可解释推荐规则含 why-not 说明，按 NO_ACTION 到 RETRAIN 分级
- 延迟标签工作流：覆盖/延迟跟踪与 bootstrap 前后对比
- HMAC 签名、SSRF 防护的 webhook 告警与 River+LightGBM challenger 显式晋升

## 适用场景

- 监控线上 ML 模型的输入分布与预测分布漂移
- 在标签延迟到达后量化评估模型是否真的退化
- 根据监控信号决定是否触发重新训练

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L8: ML monitoring that keeps four signals separate — **data drift**, **prediction
> L30: - **Evidently** is primarily an embedded reporting/snapshot-testing toolkit you run inside your own pipeline or not
> L118:     UI[Frontend<br/>vanilla JS + Plotly] -- REST + SSE --> API[FastAPI /api/v1]

## 星数曲线

```mermaid
xychart-beta
    title "abhishek-24917/modeldriftwatch 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `fbe86718847e` · [字段定义](../../DATASET.md)*
