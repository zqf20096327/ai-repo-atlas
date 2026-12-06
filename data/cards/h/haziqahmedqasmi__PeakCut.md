# haziqahmedqasmi/PeakCut

⭐ 2,207 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/haziqahmedqasmi/PeakCut) · [官网](https://peakcut.live) · 个人维护

**给创作者把长视频/直播切成带字幕竖屏短片的自托管工具**

自托管的视频切片服务：输入 YouTube/Twitch/Kick 链接或本地文件，先在本机做语音转写（sherpa-onnx，Parakeet 英文/阿拉伯语模型），再调用用户自备 key 的对话模型挑选片段，用 ffmpeg 渲染 9:16 短片并逐词加字幕，可排队或自动发布到 YouTube/Instagram/TikTok。支持直播录制边播边切、按创作者划分工作区、多账号与管理员面板。需 Python 3.10+ 与 ffmpeg；无 AI key 则不产出切片。官方另有托管版 peakcut.live。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本机语音转写，音频不离开本机（Parakeet/FastConformer 模型）
- 支持 Gemini/OpenAI/Grok/Groq/OpenRouter/Claude/Ollama 等多种 AI 后端及任意 OpenAI 兼容地址
- 直播录制滚动缓冲，依据响度、聊天活跃度与转写实时切片
- docker compose 单服务器部署（PostgreSQL+Caddy HTTPS）

## 适用场景

- 把播客/长视频批量切成 Shorts/Reels/TikTok 竖屏短片
- 直播进行中自动截取高光片段
- 为多位创作者分别管理频道、切片设置与发布规则

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L44: - **Clips from any video.** Transcribes the audio, asks an AI which moments would hold a stranger's attention, and
> L53: - **Your own AI.** Gemini, OpenAI, Grok, Groq, OpenRouter, Claude, a local model through Ollama, or anything that
> L183: Video work is done with `ffmpeg` and `yt-dlp`. Speech is transcribed with `sherpa-onnx` and NVIDIA's Parakeet


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `eca5f035a829` · [字段定义](../../DATASET.md)*
