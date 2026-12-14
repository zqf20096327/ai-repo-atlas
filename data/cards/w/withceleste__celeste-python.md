# withceleste/celeste-python

⭐ 229 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/withceleste/celeste-python) · [官网](https://withceleste.ai/) · 组织维护

**为 Python 开发者提供多模态多供应商统一的 AI SDK**

一个类型安全的 Python SDK，为文本、图像、音频、视频、嵌入等多模态操作提供统一接口，覆盖 OpenAI、Anthropic、Gemini、Mistral、Ollama 等 15+ 供应商，切换供应商只需改动一个配置字符串。基于 Pydantic 提供校验与 IDE 补全，约束在 API 调用前本地报错；不依赖供应商 SDK，直接使用 HTTP。定位为原语层而非框架，不含 agents 与 chains。MIT 许可，通过 pip/uv 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接口覆盖 15+ 供应商，单行配置切换
- 文本/图像/音频/视频/嵌入/搜索均为一等公民
- Pydantic 全量校验，调用前本地抛出约束错误
- 无供应商 SDK 依赖，纯 HTTP 实现

## 适用场景

- 在一个项目中调用多家模型供应商并随时切换
- 为应用添加图像生成、音频转录等多模态能力
- 用类型安全方式封装模型调用而不引入 agent 框架

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L29: Type-safe, modality/provider-agnostic primitives.
> L35: - **Primitives, Not Frameworks:** No agents, no chains, no magic. Just clean I/O.
> L46: ## 15+ providers. Zero lock-in.

## 星数曲线

```mermaid
xychart-beta
    title "withceleste/celeste-python 星数(近 4 点)"
    x-axis ["2026-11-15", "2026-11-26", "2026-11-28", "2026-12-14"]
    y-axis "stars" 227 --> 231
    line [228, 230, 229, 229]
```

2026-11-15 228 → 2026-12-14 229（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `f6147ea9a986` · [字段定义](../../DATASET.md)*
