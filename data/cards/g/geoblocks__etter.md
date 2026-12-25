# geoblocks/etter

⭐ 19 · Python · BSD-3-Clause · 推送 2026-12-23 · [GitHub](https://github.com/geoblocks/etter) · [官网](https://geoblocks.github.io/etter/) · 组织维护

**用 LLM 把自然语言地理查询解析为结构化空间过滤器的库**

etter 是 Camptocamp 赞助开发的 Python 库，职责单一：从多语言查询中抽取空间关系、参考地点和距离参数，输出 Pydantic 结构化的地理过滤器，供搜索引擎与空间数据库组合使用。它不负责要素识别或搜索执行，需与父应用配合完成完整搜索。基于 langchain-core 实现，支持 OpenAI、Anthropic 或本地模型；支持流式输出、自定义空间关系与置信度阈值；内置 containment/buffer/directional 等多种空间关系，可选 SwissNames3D、PostGIS 等数据源做地理解析。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仅抽取地理过滤器，单次 LLM 调用可嵌套自有输出 schema
- 多语言查询解析（英/德/法/意等）
- containment、buffer、directional、clipping 等空间关系，支持自定义与置信度阈值
- 支持 OpenAI/Anthropic/本地模型，提供同步、异步、流式与批量解析接口

## 适用场景

- 为地图搜索应用把'洛桑以北5公里'这类查询转成空间过滤器
- 在 PostGIS 数据源上解析查询并解析参考地点几何
- 与自有搜索 schema 复用同一提示词一次调用抽取多个字段

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Natural language geographic query parsing using LLMs.
> L9: etter transforms natural language location queries into structured geographic filters that can be used by search eng
> L31: - **LLM Provider Agnostic**: Works with OpenAI, Anthropic, or local models

## 星数曲线

```mermaid
xychart-beta
    title "geoblocks/etter 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-26 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `425c28598504` · [字段定义](../../DATASET.md)*
