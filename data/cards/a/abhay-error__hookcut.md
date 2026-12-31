# abhay-error/hookcut

⭐ 3 · Python · MIT · 推送 2026-11-17 · [GitHub](https://github.com/abhay-error/hookcut) · [官网](https://github.com/abhay-error/hookcut#-quick-start) · 个人维护

**本地运行的 AI 视频剪辑工具：把长视频切成竖屏短视频并配字幕**

hookcut 是一款完全在本地运行的视频剪辑工具：粘贴 YouTube 链接或本地视频文件，用 Whisper 做词级时间戳转录，本地 LLM 按 0-100 分评分并选取高光片段，MediaPipe 人脸检测保持说话人在画面中央裁切为 9:16，ffmpeg 单次渲染烧录逐词字幕并归一化响度。提供 Web 应用与 CLI 两种方式，支持 29 个开放模型并按内存提示适配。MIT 许可，无云服务、无 API key。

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

- 本地 LLM 读取转录文本并按 rubric 对候选片段评分（分数+理由）
- 29 个开放模型可选，按 RAM 提示适配；也支持 LM Studio/llama.cpp/vLLM/Jan 等 OpenAI 兼容后端
- 镜头切检测 + 人脸居中裁切为 9:16，ffmpeg 单次渲染输出 1080×1920 H.264
- 13 种字体、多风格逐词字幕，带实时预览

## 适用场景

- 把播客或长视频自动切成竖屏 Shorts/Reels/TikTok 片段
- 在无网络/不上传的前提下剪辑自己的视频内容
- 用本地模型替代订阅制云端剪辑工具处理素材

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: Paste a YouTube link or drop in a video. A local AI watches for the moments worth
> L8: posting, cuts them to 9:16, keeps the speaker in frame, and burns in animated captions.
> L124:  long video ─► transcribe ─► find highlights ─► reframe 9:16 ─► captions ─► clips/01.mp4 …
> L130: 1. **Transcribe** with Whisper (word-level timestamps), grouped into sentences.
> L45: - **🤖 29 open models, one click.** Qwen, Gemma, Llama, Nemotron, GLM, DeepSeek, Mistral,

## 星数曲线

```mermaid
xychart-beta
    title "abhay-error/hookcut 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d867b4df7d9f` · [字段定义](../../DATASET.md)*
