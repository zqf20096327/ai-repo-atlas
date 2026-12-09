# rajtilakjee/keepyourmouthshut

⭐ 75 · Python · GPL-3.0 · 推送 2026-10-30 · [GitHub](https://github.com/rajtilakjee/keepyourmouthshut) · 个人维护

**面向开发者的 AI 生成播客脚本与配音应用**

开源应用：用户输入素材后，自动生成播客脚本并合成音频配音文件，另配背景音乐输出完整剧集。后端为 Python/FastAPI，前端为 Next.js，默认 LLM 走 llmOS（Mistral-7B），默认 TTS 用 edge-tts。本 fork 增加 60db 作为 TTS/LLM/STT 的可选对等 provider，通过环境变量独立切换、可混合使用。本地安装需克隆仓库，依赖 FFMPEG、uv、Node.js 及 llmOS API key。GPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 根据用户输入生成播客脚本与音频配音
- 默认 edge-tts（en-GB-SoniaNeural）+ llmOS（Mistral-7B）
- 60db 作为可切换的 TTS/LLM/STT peer provider（含同步/流式/WebSocket）
- FastAPI 后端 + Next.js 前端，输出 zip 下载

## 适用场景

- 无需录音设备即可制作整集播客节目
- 切换或混用不同 TTS/LLM 服务商生成配音
- 本地部署播客生成流水线做二次开发

## 场景标签

`语音合成` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: KeepYourMouthShut is an AI-assisted open-source app that provides a 360-degree podcast solution 🎙️ It has a develope
> L39: - llmOS — default LLM (Mistral-7B)
> L40: - edge-tts — default TTS (`en-GB-SoniaNeural`)

## 星数曲线

```mermaid
xychart-beta
    title "rajtilakjee/keepyourmouthshut 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 74 --> 76
    line [75, 75]
```

2026-11-10 75 → 2026-12-09 75（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `de66de1bda02` · [字段定义](../../DATASET.md)*
