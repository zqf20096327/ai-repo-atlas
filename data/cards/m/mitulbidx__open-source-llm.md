# mitulbidx/open-source-llm

⭐ 12 · 推送 2026-12-16 · [GitHub](https://github.com/mitulbidx/open-source-llm) · 个人维护

**为需要无审查模型输出的用户托管 abliterated 模型推理 API**

Abitmodels 是一个托管推理平台，将 abliterated（在权重层面移除拒答机制）的语言模型通过 OpenAI 兼容的 chat/completions API 对外提供。功能包括多模型家族的托管推理、API key 管理与按 key 限流、流式与非流式输出，并提供 GGUF 量化构建以支持低资源推理。用户需注册账号生成 API key，可用性 与定价见平台页面。本仓库用于跟踪该项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容的 chat/completions 端点
- API key 管理与按 key 速率限制
- 流式与非流式输出支持
- 提供 GGUF 量化构建用于低资源推理

## 适用场景

- 通过 API 接入移除拒答机制的模型生成文本
- 需要流式输出的对话应用集成
- 低资源环境下运行量化（GGUF）版本模型

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: This repo tracks the project behind Abitmodels, a platform serving abliterated language
> L16: - OpenAI-compatible `chat/completions` endpoint

## 星数曲线

```mermaid
xychart-beta
    title "mitulbidx/open-source-llm 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 5 --> 13
    line [6, 12, 12]
```

2026-12-18 6 → 2026-12-24 12（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `97506f1b75f5` · [字段定义](../../DATASET.md)*
