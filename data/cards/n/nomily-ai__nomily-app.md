# nomily-ai/nomily-app

⭐ 1,022 · TypeScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/nomily-ai/nomily-app) · [官网](https://geekis.com) · 组织维护 · 中文 README

**BYOK 录音伴侣 App：配自有 ASR/LLM 密钥完成转录与摘要**

面向 Vobot V05E 录音笔、Apple Watch 与 iPhone 音频导入场景的原生客户端工作流：连接 BLE 录音设备下载录音并管理本地录音库，通过用户配置的 Azure Speech 或本地 faster-whisper 兼容 ASR 端点转录（Azure 支持最多 10 说话人分离），再用用户配置的 LLM 生成摘要、标题与翻译。用户自带 API key，无订阅费，第三方服务费用另付；本仓库为项目入口，含可选自托管服务器与 Docker 部署栈，可运行客户端在 nomily-ios 与 nomily-android 仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 iOS/Apple Watch 与 Android 实现，非跨平台封装
- 支持 Azure Speech 或本地 faster-whisper 兼容 ASR 端点，Azure 可分离最多 10 个说话人
- LLM 摘要支持 OpenAI/Anthropic/Gemini/OpenRouter/Ollama 及自定义 OpenAI 兼容端点
- 可选自托管服务器，提供 Docker 部署栈并支持 agent 经 MCP 访问

## 适用场景

- 用自有 API key 把录音转成文字并生成摘要
- 在同一局域网内用本地 Whisper 与 Ollama 完成离线转录摘要
- 通过 Apple Watch 录音并同步到 iPhone 处理

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L104: - Transcribes live or recorded audio through Azure Speech or a user-operated
> L107: - Generates summaries, titles, and translations with a configured LLM provider:

## 星数曲线

```mermaid
xychart-beta
    title "nomily-ai/nomily-app 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1012 --> 1021
    line [1013, 1014, 1015, 1017, 1018, 1019, 1017, 1016, 1015, 1016, 1017, 1019, 1020, 1020]
```

2026-11-19 1,013 → 2026-12-18 1,020（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `031a9ac10d8d` · [字段定义](../../DATASET.md)*
