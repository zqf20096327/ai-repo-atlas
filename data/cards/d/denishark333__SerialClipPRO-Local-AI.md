# denishark333/SerialClipPRO-Local-AI

⭐ 117 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/denishark333/SerialClipPRO-Local-AI) · [官网](https://www.serialclip.pro/) · 个人维护

**给主播/播客主：本地 AI 从 VOD 自动选出精彩片段并生成竖版字幕视频**

Windows 桌面应用，读取 Twitch、YouTube、Kick 的 VOD 或本地视频，用转录与本地 LLM 打分挑选精彩时刻，生成 9:16 竖版剪辑，带动画字幕、AI 建议的标题与发布文案。默认用内置 Ollama 本地运行（Gemma 4 12B 或 Llama 3.1 8B），也可切换 Gemini、ChatGPT 账号或任意 OpenAI 兼容端点，此时仅文本出站。提供混合/深度/音频峰值三种 AI 分析模式及无 AI 的手动分段模式；无显卡时可运行但更慢。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 AI 选段：Ollama 默认，转录与渲染默认不出站
- 三种 AI 分析模式加无 AI 手动分段模式
- Podcast/Webcam/React 场景的自动人物取景（Studio Mode）
- 安装器内置 FFmpeg、Ollama、Whisper，无需另装组件

## 适用场景

- 直播结束后自动从整场 VOD 切出竖版短片
- 播客多机位画面自动跟随发言人做分屏/特写
- 手动标记多个视频片段合并为一条剪辑
- 本地生成字幕、水印与发布文案后自行发布

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L18: Serial ClipPRO: local AI finds the best moments of your VODs and turns them into vertical clips with subtitles
> L53: |**Local AI** (default)|Runs on your PC with Ollama. The speech text does not leave it.|
> L182: A local app that turns files and VODs from Twitch, YouTube and Kick into vertical clips. React interface, FastAPI 

## 星数曲线

```mermaid
xychart-beta
    title "denishark333/SerialClipPRO-Local-AI 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 112 --> 116
    line [113, 115]
```

2026-12-23 113 → 2026-12-24 115（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `3de86c22f482` · [字段定义](../../DATASET.md)*
