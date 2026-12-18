# hajdu-patrik/clippy

⭐ 107 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/hajdu-patrik/clippy) · [官网](https://clippyai.vercel.app) · 个人维护

**本地 AI 视频切片工具：长视频一键生成带字幕的竖屏 9:16 短片**

在本地电脑上把视频、播客或直播（YouTube、TikTok、Twitch 等）转换为竖屏 9:16 短片：用本地 LLM（Qwen3-14B via Ollama）挑选高吸引力片段、切掉空话与填充词、虚拟相机跟拍说话者、逐词动画字幕、手机端响度处理。提供 ChatGPT 风格的聊天界面与 CLI 两种入口，剪辑操作通过自然语言对话完成，每次修改生成新版本并支持撤销。无订阅、不上传；推荐 NVIDIA GPU，也可在 CPU 上运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 LLM（Qwen3-14B via Ollama）挑选片段并全局重排
- 虚拟相机：镜头检测、人脸跟踪、活跃说话者识别
- 逐词动画字幕 + 语音 EQ/压缩/两遍 −14 LUFS 响度处理
- 聊天式编辑：自然语言转为经校验的剪辑操作，先 dry run 再执行

## 适用场景

- 把播客和直播流切成 TikTok/Shorts/Reels 竖屏短片
- 通过对话让 AI 帮我改字幕、加文字、调速度
- 剪片代理 campaign：按 brief 批量切片并读取播放量结算
- 本地离线处理，不想把视频上传到云端

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L20: **Clippy** turns a video, podcast or stream (YouTube, TikTok, Instagram, Twitch, Kick, Facebook…) into vertical **9
> L23: * **picks the moments with the strongest hooks** with a local LLM (Qwen3-14B through Ollama), ranked against each o
> L67: |`clippy llm [mode]`|show or change the AI (`ollama`, `openrouter`, `claude`, `codex`, `none`); `--model`, `--test`

## 星数曲线

```mermaid
xychart-beta
    title "hajdu-patrik/clippy 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 43 --> 112
    line [48, 53, 55, 57, 60, 65, 68, 70, 71, 70, 73, 76, 79, 81, 85, 88, 89, 92, 99, 97, 99, 100, 103, 104, 105, 107]
```

2026-11-19 48 → 2026-12-18 107（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `cda2c104d811` · [字段定义](../../DATASET.md)*
