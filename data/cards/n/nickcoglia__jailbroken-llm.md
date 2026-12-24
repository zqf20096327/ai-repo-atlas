# nickcoglia/jailbroken-llm

⭐ 13 · 推送 2026-12-16 · [GitHub](https://github.com/nickcoglia/jailbroken-llm) · 个人维护

**通过 OpenAI 兼容 API 提供无审查模型的平台**

Abitmodels 的项目仓库，托管经 abliterated 处理的语言模型：在权重层面移除模型的拒绝机制后，通过标准 OpenAI 兼容的 chat/completions 端点对外提供推理服务。功能包括多模型家族的托管推理、API key 管理与按 key 限流、流式与非流式输出。模型侧提供量化 GGUF 版本以支持低资源推理。注册后生成 API key 并查看模型可用性与定价，用户通过 API 调用直接获得模型生成结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容的 chat/completions 端点
- 权重级移除拒绝机制的 abliterated 模型家族
- API key 管理与按 key 限流
- 量化 GGUF 版本支持低资源推理

## 适用场景

- 通过 OpenAI 兼容 API 调用无审查模型生成文本
- 管理多个 API key 并按 key 控制调用频率
- 在低资源环境下运行量化 GGUF 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: This repo tracks the project behind Abitmodels, a platform serving abliterated language
> L16: - OpenAI-compatible `chat/completions` endpoint

## 星数曲线

```mermaid
xychart-beta
    title "nickcoglia/jailbroken-llm 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 5 --> 15
    line [6, 14, 13, 13]
```

2026-12-18 6 → 2026-12-24 13（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `97506f1b75f5` · [字段定义](../../DATASET.md)*
