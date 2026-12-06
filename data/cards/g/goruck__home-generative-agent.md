# goruck/home-generative-agent

⭐ 389 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/goruck/home-generative-agent) · [官网](https://community.home-assistant.io/t/a-generative-agent-integration-based-on-langchain-and-langgraph/864923) · 个人维护

**让 Home Assistant 用户用自然语言控制全屋并生成自动化的 AI agent 集成**

一个 Home Assistant 集成（HGA），内置基于 LangGraph 的 agent：通过工具控制任意 HA 实体、用自然语言生成并注册自动化 YAML、分析摄像头画面与人脸、维护 pgvector 中的长期语义记忆，并提供 Sentinel 异常检测引擎（确定性规则告警，LLM 仅建议不执行）。支持 OpenAI/Gemini/Anthropic 云端模型或 Ollama/OpenAI 兼容服务器完全本地运行，含内置 STT/TTS 供应商。要求 HA 2026.8+、HACS 或手动安装，以及 PostgreSQL with pgvector。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LangGraph agent 通过工具控制 HA 实体并生成真实自动化 YAML
- pgvector 长期语义记忆，跨对话按人记忆偏好
- Sentinel 异常引擎：确定性安全规则 + HA 安全审计，LLM 只建议不执行
- 云端（OpenAI/Gemini/Anthropic）与本地（Ollama/OpenAI 兼容）模型均可

## 适用场景

- 用对话直接控制灯光、开关等全屋设备
- 用一句话生成并注册 Home Assistant 自动化
- 摄像头画面分析、人脸识别与异常告警推送
- 本地模型运行，家庭数据不出内网

## 场景标签

`AI 助手` `工作流自动化` `人脸识别` · 领域:效率与自动化

## 证据(README 行号)

> L13: A Home Assistant integration that brings a generative AI agent into your smart home. Talk to your home, create auto
> L21: Most AI conversation integrations are prompt passthroughs: they forward your words to an LLM and read back the answ
> L37: |**Cloud and edge models**|Use OpenAI, Gemini, Anthropic, or run everything locally with Ollama or any OpenAI-compa

## 星数曲线

```mermaid
xychart-beta
    title "goruck/home-generative-agent 星数(近 14 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 361 --> 391
    line [363, 376, 377, 378, 380, 382, 383, 384, 385, 386, 387, 388, 389, 389]
```

2026-11-06 363 → 2026-12-06 389（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1da077018a03` · [字段定义](../../DATASET.md)*
