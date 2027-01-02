# lpalbou/AbstractCore

⭐ 14 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/lpalbou/AbstractCore) · [官网](https://www.abstractcore.ai) · 个人维护

**面向 Python 开发者的统一 LLM 抽象层，屏蔽多家模型提供商差异**

为 Python 应用提供单一 `create_llm(...)` 接口，统一对接本地运行时、自托管服务器、云 API 与 OpenAI 兼容网关，支持文本、图像、语音、音乐、视频与 3D 能力的生成与理解。核心机制包括通用工具调用（原生+提示语法）、Pydantic 结构化输出、会话记忆、策略驱动的媒体回退、模型显式下载（不静默下载权重）以及可选的 OpenAI 兼容 /v1 网关服务器。默认 pip 安装即可用云端提供商，本地引擎需额外 extras。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 `create_llm(...)` API 覆盖本地/自托管/云/OpenAI 兼容后端
- 提供通用 /v1 端点服务器与多提供商路由
- 支持工具调用、结构化输出、会话记忆与媒体输入回退策略
- 提供 agent skill（SKILL.md）与 llms.txt 供 AI 助手查询文档

## 适用场景

- 让同一份应用代码在离线本地模型与云端 API 之间切换
- 为需要本地推理的隐私敏感助手与边缘部署提供基础层
- 通过 /v1 网关为已有 OpenAI API 的应用接入多提供商

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L36: AbstractCore is an offline-capable, open-source-first LLM infrastructure layer
> L45: The goal is simple: put LLM capability at your fingertips without tying your
> L51: The default install (`pip install abstractcore`) runs every remote provider with

## 星数曲线

```mermaid
xychart-beta
    title "lpalbou/AbstractCore 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-27", "2027-01-02"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-04 13 → 2027-01-02 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4e8ef21b6858` · [字段定义](../../DATASET.md)*
