# mloda-ai/mloda

⭐ 103 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/mloda-ai/mloda) · [官网](https://mloda.ai) · 组织维护

**给 AI agent 与 ML 管道的声明式数据接入框架**

以插件为核心的 Python 数据接入层：用户声明需要什么数据，mloda 通过依赖解析自动链接插件并交付结果。三类插件（FeatureGroup 定义转换、ComputeFramework 指定执行后端、Extender 挂载日志/校验/溯源），内置 lineage 可将结果追溯至数据源，同一声明可在 pandas、PyArrow、Polars、Spark 等后端运行。面向 AI agent、ML 管道与数据科学场景，提供 LLM 工具函数、上下文组装、RAG 特征链三种使用模式。限制：不适合单库简单查询、一次性脚本与实时流场景。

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

- 声明式 API：agent 只描述 WHAT，mloda 解析依赖并交付数据
- 内置 lineage，结果可追溯至数据源
- 多计算框架混合路由（pandas/Polars/Spark 等）
- 三种 AI 使用模式：LLM 工具函数、上下文窗口组装、RAG 特征链

## 适用场景

- 让 agent 通过声明式工具函数获取多源数据
- 为 RAG 管道声明式串联检索、校验、脱敏步骤
- 跨 notebook 与生产环境复用特征插件
- 需要审计与调试的数据访问溯源

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L9: > **Declarative data access for AI agents. Describe what you need - mloda delivers it.**
> L48: |Give AI agents data access|Declarative API - agents describe WHAT, not HOW|
> L78: **mloda is the connection layer** - separating WHAT you compute from HOW you compute it. Plugins define transformat

## 星数曲线

```mermaid
xychart-beta
    title "mloda-ai/mloda 星数(近 10 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-20", "2026-11-26", "2026-11-27", "2026-11-29"]
    y-axis "stars" 95 --> 104
    line [96, 97, 98, 99, 96, 100, 101, 102, 103, 103]
```

2026-10-27 96 → 2026-11-29 103（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `e9734387a595` · [字段定义](../../DATASET.md)*
