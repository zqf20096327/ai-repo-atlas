# nomily-ai/nomily-app

⭐ 1,024 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/nomily-ai/nomily-app) · [官网](https://geekis.com) · 组织维护 · 中文 README

**BYOK 录音伴侣应用：录音转写、说话人分离与 AI 摘要**

面向 iOS/Apple Watch 与 Android 的原生录音伴侣客户端（可运行客户端在 nomily-ios/nomily-android 仓库），本仓库为项目入口并含可选自托管网关。工作流：从 Vobot V05E BLE 录音笔、Apple Watch 或 iPhone 导入获取录音，经用户配置的 Azure Speech 或本地 faster-whisper 兼容 ASR 端点转写（Azure 支持最多 10 说话人分离），再用用户配置的 LLM 生成摘要、标题与翻译。用户自带 API key，无订阅费，第三方服务费用另付。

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

- 支持 Azure Speech 与本地 faster-whisper 兼容 ASR 端点（WebSocket 12300 / HTTP 12301）
- 摘要/标题/翻译可接 OpenAI、Anthropic、Gemini、OpenRouter、Ollama 或自定义 OpenAI 兼容端点
- 提供 iOS/Apple Watch 与 Android 原生实现及可选 Docker 自托管网关
- 可选 iCloud Drive/NAS/Nextcloud 存储录音与转写

## 适用场景

- 会议/访谈录音自动转写并生成摘要与思维导图
- 不依赖云服务商，在局域网内用本地 Whisper 与 Ollama 完成转写和摘要
- 配合 Vobot V05E 录音笔在 iPhone/Apple Watch 上管理录音库

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L21: **BYOK voice-recording companion for Vobot V05E, Apple Watch, and audio imported on iPhone —
> L104: - Transcribes live or recorded audio through Azure Speech or a user-operated
> L107: - Generates summaries, titles, and translations with a configured LLM provider:

## 星数曲线

```mermaid
xychart-beta
    title "nomily-ai/nomily-app 星数(近 15 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 1013 --> 1025
    line [1014, 1015, 1017, 1018, 1019, 1017, 1016, 1015, 1016, 1017, 1019, 1020, 1022, 1023, 1024]
```

2026-11-25 1,014 → 2026-12-24 1,024（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `6e873e9caa9c` · [字段定义](../../DATASET.md)*
