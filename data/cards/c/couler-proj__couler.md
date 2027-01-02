# couler-proj/couler

⭐ 943 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/couler-proj/couler) · [官网](https://couler-proj.github.io/couler/index.html) · 组织维护 · 中文 README

**为开发者提供跨工作流引擎的统一 ML 工作流构建接口**

Couler 是云上机器学习工作流的统一编程接口系统：用同一套 Python SDK 定义工作流 DAG，提交到工作流引擎编排执行，当前仅支持 Argo Workflows 后端（Airflow 支持约 40-50% API）。机制上引入中间表示（IR）描述工作流 DAG，支持大工作流自动并行拆分、工件动态缓存以减少冗余计算，并集成 LLM 从自然语言描述生成工作流代码、通过 Dataset/Model Card 自动调参。已被列入 CNCF Cloud Native Landscape。需 Kubernetes 集群上部署 Argo Workflows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一编程接口定义工作流，与具体引擎解耦（当前后端为 Argo Workflows）
- 通过 IR 描述 DAG，支持大工作流自动并行优化与工件动态缓存
- 集成 LLM 从自然语言描述生成统一编程代码
- 通过 Dataset Card 与 Model Card 集成实现自动超参调优

## 适用场景

- 在 Kubernetes 上用 Python 构建并提交 Argo Workflows
- 将大体积 ML 工作流拆分并行以优化执行
- 用自然语言描述生成工作流定义代码
- 对工作流工件做缓存以容忍故障和减少重复计算

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: * Couler is a system designed for unified machine learning workflow optimization in the cloud. Couler endeavors to p
> L40: * Automation: Couler integrates LLMs in unified programming code generation. By leveraging LLMs, Couler facilitates
> L48: * Couler currently only supports Argo Workflows. Please see instructions here

## 星数曲线

```mermaid
xychart-beta
    title "couler-proj/couler 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-14", "2026-12-19", "2026-12-31", "2027-01-02"]
    y-axis "stars" 941 --> 945
    line [942, 943, 944, 943, 943]
```

2026-12-12 942 → 2027-01-02 943（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `1a24afc0a546` · [字段定义](../../DATASET.md)*
