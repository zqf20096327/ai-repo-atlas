# redhat-performance/configiq

⭐ 24 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/redhat-performance/configiq) · [官网](https://configiq.io) · 组织维护

**为工程师与基础设施团队做 LLM 推理容量估算与成本建模的工具**

ConfigIQ 提供 LLM 推理容量估算、GPU 对比与成本建模的 Web 工具，包含性能估算、批量/量化定价、KV Cache 内存分析、GPU 对比、混合云节省、路由经济学与多节点集群成本七个工具模块。同一代码库可作为公开站点、Kubernetes 独立部署和 OpenShift AI 控制台社区插件三种形态运行，站点匿名访问且不持有集群凭据。基于 Next.js + PatternFly 构建，依赖 AISimulators REST API 做多模拟器估算。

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

- 七个工具模块：性能估算、容量推荐、KV Cache 计算、GPU 对比、混合节省、路由经济学、集群成本
- 三种运行形态：公开站点、Kubernetes 独立部署、OpenShift AI 控制台插件
- 经实测验证的性能包络分类器，由 Triton FIL 提供
- 匿名访问，不持有集群凭据

## 适用场景

- 部署 LLM 服务前估算 GPU 显存与成本
- 对比不同 GPU 在内存、吞吐与成本上的表现
- 评估云、本地与混合部署策略的成本差异
- 在 OpenShift AI 控制台内嵌使用估算工具

## 场景标签

 · 领域:LLM 基础设施/容量与成本规划

## 证据(README 行号)

> L5: LLM inference sizing, GPU comparison, and cost modeling for engineers and infrastructure teams.
> L41: |**Performance**|Fast GPU memory and cost estimate from model + load profile|
> L51: One codebase serves the public site, a Kubernetes install, and an OpenShift AI

## 星数曲线

```mermaid
xychart-beta
    title "redhat-performance/configiq 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-26"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-27 23 → 2026-12-26 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `976d259b2f9e` · [字段定义](../../DATASET.md)*
