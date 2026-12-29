# KevinBonnoron/sirene

⭐ 14 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/KevinBonnoron/sirene) · 个人维护

**自托管多后端 TTS 平台，带语音克隆与 Web UI**

自托管的文本转语音平台，通过统一 Web 界面调用多个 TTS 后端：本地引擎（Qwen3-TTS、Piper、Kokoro、CosyVoice3、Chatterbox、OmniVoice、ZONOS3）与云端语音（ElevenLabs、OpenAI）。支持上传音频样本做 zero-shot 声音克隆、从 Web UI 按需下载管理模型、SSE 实时显示生成进度，并集成 Whisper 语音转文字。架构分两个 Docker 镜像：Go 单二进制的 Web/API/数据库服务与独立推理 worker。提供安装脚本一键部署，前端开发需 Bun 与 Go。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多后端 TTS：单一界面切换本地与云端语音
- 上传音频样本的 zero-shot 声音克隆
- Web UI 内按需下载与管理 TTS 模型
- 集成 Whisper 语音转文字

## 适用场景

- 在自己服务器上搭建私有的文本转语音服务
- 用自定义音频样本创建专属克隆音色
- 统一管理多个 TTS 模型的下载与切换

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L7: Self-hosted multi-backend text-to-speech platform with voice cloning and a modern web UI.
> L31: - **Multi-backend TTS** - Choose native or cloud voices from a single interface
> L36: - **Self-hosted** - Two Docker images: a single Go binary for the web/API/database, and one for inference

## 星数曲线

```mermaid
xychart-beta
    title "KevinBonnoron/sirene 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-11-30 14 → 2026-12-29 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4fdce218c6d6` · [字段定义](../../DATASET.md)*
