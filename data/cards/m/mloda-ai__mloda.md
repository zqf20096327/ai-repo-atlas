# mloda-ai/mloda

⭐ 103 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/mloda-ai/mloda) · [官网](https://mloda.ai) · 组织维护

**AI/ML 的声明式数据访问层：描述所需，自动解析交付**

插件化的 Python 数据访问框架，面向 AI agent、ML 流水线与数据科学场景。用户以声明式 API 描述需要什么数据，框架解析依赖、串联插件并交付结果，提供内置 lineage 溯源。三类插件（FeatureGroup/ComputeFramework/Extender）分别定义转换、执行后端与日志校验钩子；同一请求可运行于 pandas、PyArrow、Polars 等后端。README 给出 LLM 工具调用、上下文组装、RAG 特征链三种使用模式，并说明不适用于单库简单查询、一次性脚本与低延迟流式场景。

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

- 声明式 API：agent 描述 WHAT，框架解析依赖并解析完整链路
- 内置 lineage，结果可追溯至源数据
- ComputeFramework 后端可混用（pandas/PyArrow/Polars），并可扩展
- 插件模板化结构，README 称可供 AI 生成插件

## 适用场景

- 让 agent 声明式获取多源数据并保留审计溯源
- 构建多步骤 RAG 流水线（校验/检索/脱敏链式声明）
- 跨 notebook 与生产环境复用同一套数据转换插件

## 场景标签

`RAG` `MLOps` · 领域:知识与检索

## 证据(README 行号)

> L9: > **Declarative data access for AI agents. Describe what you need - mloda delivers it.**
> L48: |Give AI agents data access|Declarative API - agents describe WHAT, not HOW|
> L69: mloda's architecture follows three roles: **providers** (define plugins), **users** (access data), and **stewards**

## 星数曲线

```mermaid
xychart-beta
    title "mloda-ai/mloda 星数(近 10 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-20", "2026-11-26", "2026-11-27", "2026-11-30"]
    y-axis "stars" 95 --> 104
    line [96, 97, 98, 99, 96, 100, 101, 102, 103, 103]
```

2026-10-28 96 → 2026-11-30 103（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `04cbb88cc884` · [字段定义](../../DATASET.md)*
