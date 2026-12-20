# withceleste/celeste-python

⭐ 229 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/withceleste/celeste-python) · [官网](https://withceleste.ai/) · 组织维护

**多模态 AI 的 Python SDK：一套接口接入 15+ 提供商**

面向开发者的 Python 原语库（非框架）：为文本、图像、音频、视频、嵌入、搜索、实时连接等多模态操作提供统一接口，覆盖 OpenAI、Anthropic、Gemini、Mistral 等 15+ 提供商；全量 Pydantic 校验与 IDE 自动补全，参数约束在调用前本地报错；切换提供商仅需改一处配置字符串，无厂商 SDK 依赖，纯 HTTP 调用。通过 PyPI 安装，MIT 许可。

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

- 统一接口接入 15+ 提供商，切换仅改一处配置
- 文本/图像/音频/视频/嵌入/搜索均为一等公民
- Pydantic 全量校验与 IDE 自动补全，约束在 API 调用前本地报错
- 不含 agent/chain，仅提供 I/O 原语

## 适用场景

- 在不同 LLM/多模态提供商之间避免绑定单一厂商
- 以类型安全方式调用图像生成、音频转写、嵌入等操作
- 替代为每家提供商分别学习 SDK 的接入方式

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L29: Type-safe, modality/provider-agnostic primitives.
> L31: - **Unified Interface:** One API for OpenAI, Anthropic, Gemini, Mistral, and 14+ others.
> L35: - **Primitives, Not Frameworks:** No agents, no chains, no magic. Just clean I/O.

## 星数曲线

```mermaid
xychart-beta
    title "withceleste/celeste-python 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-11-28", "2026-12-20"]
    y-axis "stars" 227 --> 231
    line [228, 230, 229, 229]
```

2026-11-21 228 → 2026-12-20 229（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `cc3ba104aecf` · [字段定义](../../DATASET.md)*
