# Jrgil20/contextreel

⭐ 3 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Jrgil20/contextreel) · 个人维护

**本地运行的 audio-first 视频生成器：一个 brief 产出 MP4**

基于 Node.js 的本地视频生成管线：用户填写一次上下文（主题、受众、目标、要点、品牌色、CTA），系统自动完成脚本、语音合成、场景合成、字幕与渲染，并用 ffprobe 测量实际音频时长来对齐画面与字幕。每次运行记录自检迭代日志（脚本、时长、构图、渲染校验），自动修正并通过后渲染。默认使用本地脚本合成器与 Kokoro 本地语音，无需 API key；可选接入 OpenAI 兼容 LLM 与 ElevenLabs。渲染依赖 HyperFrames（HTML/CSS/GSAP）与 FFmpeg 在本机完成，Web 服务默认仅监听 127.0.0.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 自检循环：脚本、语音时长、构图、渲染四阶段自动修正并记录迭代日志
- audio-first：先用 ffprobe 测量每段语音实际时长再构建场景与字幕
- 无需 API key 的默认路径：本地脚本合成器 + Kokoro 本地语音（支持西班牙语/英语）
- 语音自动降级链：ElevenLabs → Kokoro → Windows SAPI → 静音，音频归一化到 −16 LUFS

## 适用场景

- 从一段 brief 一键生成竖屏短视频（TikTok/Reels/Shorts 安全区）
- 带结构化脚本的多分钟解说/学术长视频渲染
- 完全本地离线生成，文件与密钥不出本机

## 场景标签

`语音合成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: ContextReel es un **creador de videos ligero, local y *audio-first***: escribes el contexto una sola vez (tema, audi
> L7: No es un wrapper de una API de video generativo: es un pipeline transparente y auditable que usa **HyperFrames** (co
> L94: - **LLM opcional** (compatible con OpenAI: DeepSeek, OpenAI, Ollama local…): se activa con `CONTEXTREEL_LLM_BASE_UR

## 星数曲线

```mermaid
xychart-beta
    title "Jrgil20/contextreel 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `2da326408c39` · [字段定义](../../DATASET.md)*
