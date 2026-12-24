# spiceai/cookbook

⭐ 28 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/spiceai/cookbook) · 组织维护

**Spice.ai OSS 官方示例集：数据与 AI 应用的上手配方**

Spice.ai OSS 的 cookbook 仓库，收录按场景组织的示例配方（recipes），每个配方为独立可运行示例，演示 Spice.ai 运行时的特定用法：联邦 SQL 查询、数据加速器、本地与托管模型接入、向量/全文混合检索、多种数据连接器与目录连接器、客户端 SDK（Rust/Python/Go/JavaScript/Java）、Kubernetes/Docker 部署、性能基准与安全配置。面向需要用 Spice.ai 构建和部署数据与 AI 应用的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖数据连接器、目录连接器、模型接入、检索、部署、SDK 的配方目录
- 本地模型运行配方：llama.cpp/Metal 在 Mac 上运行 Qwen/GLM/DeepSeek/Kimi
- Hybrid-Search 结合关键词与向量检索；`ai()` SQL 函数在查询中调用 LLM
- 部署配方含 Kubernetes、Docker、Sidecar 与微服务架构

## 适用场景

- 按配方快速上手 Spice.ai 的联邦 SQL 与数据加速
- 查找在本地 Mac 运行开源模型的示例
- 为 Superset/Grafana 等客户端接入 Spice 数据源

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L1: # Spice.ai OSS Cookbook
> L3: Welcome to the Spice.ai OSS Cookbook—a comprehensive collection of recipes for building and deploying data & AI appl
> L49: - Language Model Evaluations - Use Spice to evaluate language models. Spice `v1.x` only: the evaluation subsystem w

## 星数曲线

```mermaid
xychart-beta
    title "spiceai/cookbook 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-25 28 → 2026-12-24 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `70bffb19cadf` · [字段定义](../../DATASET.md)*
