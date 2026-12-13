# goruck/home-generative-agent

⭐ 391 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/goruck/home-generative-agent) · [官网](https://community.home-assistant.io/t/a-generative-agent-integration-based-on-langchain-and-langgraph/864923) · 个人维护

**给 Home Assistant 用户的生成式 AI agent 集成，用自然语言控制家居**

以 Home Assistant 集成形式安装的生成式 AI agent，基于 LangGraph 构建：通过工具控制 HA 实体、用自然语言创建并注册自动化、分析摄像头画面并做人脸识别，Sentinel 引擎以确定性规则监测安全隐患并通过 LLM 辅助判断。依赖 pgvector 提供跨会话的长期语义记忆，内置 STT/TTS provider 可接入 Assist 语音管线。需 Home Assistant 2026.8+、HACS 与 PostgreSQL/pgvector，人脸识别与本地语音服务为可选组件。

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

- LangGraph agent 通过工具控制 HA 实体并写真实自动化 YAML（含关键操作的 PIN 确认）
- 摄像头运动触发分析与异常检测，支持 Axis/Ring/Reolink/UniFi Protect 等摄像头
- Sentinel 确定性规则引擎做安全审计与手机告警，LLM 仅建议不执行
- pgvector 长期语义记忆，可按人管理、查询与遗忘

## 适用场景

- 用对话直接控制家里所有接入 Assist 的设备
- 用一句话创建智能家居自动化
- 摄像头识别家人并对陌生人触发告警
- 让 AI 定期审计家庭网络安全状况

## 场景标签

`人脸识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L13: A Home Assistant integration that brings a generative AI agent into your smart home. Talk to your home, create auto
> L21: Most AI conversation integrations are prompt passthroughs: they forward your words to an LLM and read back the answ
> L72: |Model provider|At least one of: OpenAI, Gemini, Anthropic, Ollama, or any OpenAI-compatible server|

## 星数曲线

```mermaid
xychart-beta
    title "goruck/home-generative-agent 星数(近 14 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-13"]
    y-axis "stars" 376 --> 392
    line [377, 378, 380, 382, 383, 384, 385, 386, 387, 388, 389, 390, 391, 391]
```

2026-11-14 377 → 2026-12-13 391（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `d1bdaa7de71e` · [字段定义](../../DATASET.md)*
