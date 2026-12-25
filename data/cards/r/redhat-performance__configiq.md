# redhat-performance/configiq

⭐ 24 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/redhat-performance/configiq) · [官网](https://configiq.io) · 组织维护

**为工程师与基础设施团队做 LLM 推理 GPU 规模估算与成本建模**

提供一组 LLM 推理容量规划工具：基于模型与负载画像做 GPU 内存与成本估算、含批处理与量化的详细规模推荐、KV 缓存容量分析、GPU 跨内存/吞吐/成本对比、云/本地/混合成本节省建模、多节点集群成本估算与模型分层路由经济性分析。基于 Next.js + PatternFly 构建，后端调用 AISimulators REST API，并维护经验训练的性能包络分类器（由 Triton FIL 服务），仅对验证过的模型-硬件对给出判定。同一代码库可作公共站点、Kubernetes 独立部署或 OpenShift AI 仪表盘社区插件运行；站点匿名且不持有集群凭证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个工具覆盖性能估算、KV 缓存分析、GPU 对比、集群与路由成本建模
- 基于经验数据训练的性能包络分类器，由 Triton FIL 服务
- 同一代码库支持公共站点、Kubernetes 独立部署与 OpenShift AI 插件三种形态
- 站点匿名运行，不持有集群凭证

## 适用场景

- 部署 LLM 服务前估算所需 GPU 内存与节点规模
- 在云端、本地与混合部署之间比较推理成本
- 为不同模型选型比较 GPU 的吞吐与成本
- 在 OpenShift AI 仪表盘中作为插件直接创建 serving 资源

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: LLM inference sizing, GPU comparison, and cost modeling for engineers and infrastructure teams.
> L75: ConfigIQ maintains empirically trained performance-envelope classifiers for
> L124: |Backend APIs|AISimulators for multi-simulator sizing, estimation, and capabilities; aicostings for pricing|

## 星数曲线

```mermaid
xychart-beta
    title "redhat-performance/configiq 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-05", "2026-12-25"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-26 23 → 2026-12-25 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1e51777e1a4a` · [字段定义](../../DATASET.md)*
