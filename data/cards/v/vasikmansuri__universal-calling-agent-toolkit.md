# vasikmansuri/universal-calling-agent-toolkit

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/vasikmansuri/universal-calling-agent-toolkit) · 个人维护

**为既有 AI 电话呼叫代理提供电话适配、音频管线、邮箱采集与 RAG 组件**

一组 TypeScript + Python 双语言的组件库，位于电话服务与用户已有的语音代理之间：提供 Twilio/Plivo/Telnyx/Vonage 适配器及通用 WebSocket、RTP、WAV 输入，统一的音频管线（G.711 解码、重采样、20ms 分帧、可插拔降噪链），口述邮箱地址的结构化采集，STT 转写去重（含 Deepgram 实时适配器），以及带租户/ACL 校验和引用的 RAG 集成。零运行时依赖，通过 JSON Schema 契约保证两语言行为一致；尚未发布到 npm/PyPI，需从仓库构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四种电话服务商适配器，外加通用 JSON WebSocket、RTP/SIP 与 WAV 批处理输入
- 统一音频管线，STT 接收经处理的音频流
- 邮箱口述地址采集，支持逐字母拼读与澄清追问
- 带租户与 ACL 强制、引用的 RAG，可对接 LangChain/LlamaIndex

## 适用场景

- 给已有电话语音代理接入统一的电话服务商适配层
- 在呼叫流程中可靠采集来电者邮箱地址
- 为电话音频搭建 STT 前处理与转写事件去重
- 在多租户呼叫代理中加权限受控的 RAG 问答

## 场景标签

`Agent 框架` `RAG` `语音识别` · 领域:Agent 开发

## 证据(README 行号)

> L11:  Plug reliable telephony, clean audio, email capture, speech-to-text and RAG into the AI calling agent you already 
> L27: This toolkit fixes both **without replacing your stack**. Your LLM, prompts and call flow stay yours. You get small
> L63: Each box is independent: use the email capture alone, or the adapters alone. The toolkit never opens servers or pic

## 星数曲线

```mermaid
xychart-beta
    title "vasikmansuri/universal-calling-agent-toolkit 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-01"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-03 13 → 2027-01-01 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `b544c1bd2994` · [字段定义](../../DATASET.md)*
