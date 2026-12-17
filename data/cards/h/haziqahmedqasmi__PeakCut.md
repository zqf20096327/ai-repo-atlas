# haziqahmedqasmi/PeakCut

⭐ 2,340 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/haziqahmedqasmi/PeakCut) · [官网](https://peakcut.live) · 个人维护

**给内容创作者：把长视频/直播自动剪成带字幕竖版短视频**

自托管的开源视频剪辑工具：输入 YouTube/Twitch/Kick 链接或本地文件，转录音频后由 AI 选取值得剪的时刻，渲染为 9:16 字幕片段，支持直播边录边剪、按创作者管理工作区、连接 YouTube/Instagram/TikTok 排队或自动发布。支持约 20 家 AI 服务与本地模型，需自备 AI key；语音转写在本地用 sherpa-onnx 运行。需 Python 3.10+ 与 ffmpeg，另有 peakcut.live 托管版。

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

- 直播滚动缓冲录制，结合响度、聊天活跃度与转写实时剪辑
- 支持 Gemini/OpenAI/Claude/Ollama 等 20 余种 AI 接入，兼容 OpenAI 格式
- 可选缓冲式质量复审：批量 10-15 分钟画面+转写联合判定，每小时限片数
- 语音转写在本地运行，音频不出本机；支持阿拉伯语语音模型

## 适用场景

- 把播客或长视频批量剪成 Shorts/Reels/TikTok 片段
- 直播进行中自动截取高光时刻
- 为多位创作者分别管理工作区与发布排期
- 用本地 Ollama 模型自托管剪辑流程

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L44: - **Clips from any video.** Transcribes the audio, asks an AI which moments would hold a stranger's attention, and
> L53: - **Your own AI.** Gemini, OpenAI, Grok, Groq, OpenRouter, Claude, a local model through Ollama, or anything that
> L96: pip install -r requirements.txt

## 星数曲线

```mermaid
xychart-beta
    title "haziqahmedqasmi/PeakCut 星数(近 10 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 2194 --> 2353
    line [2207, 2244, 2263, 2290, 2299, 2310, 2311, 2323, 2333, 2340]
```

2026-12-06 2,207 → 2026-12-17 2,340（+133）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `256e497aeb6c` · [字段定义](../../DATASET.md)*
