# utkualsir/sharkyclips

⭐ 44 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/utkualsir/sharkyclips) · [官网](https://utkualsir.github.io/sharkyclips-site/) · 个人维护 · 中文 README

**本地运行的直播切片工具：自动找出精彩片段并发布短视频**

面向主播的桌面应用，读取 Twitch、YouTube、Kick 的 VOD 或本地视频文件，自动检测精彩片段（音量峰值、笑声、弹幕爆发、游戏 HUD 事件）、生成 9:16 竖版切片、静音脏话并撰写标题与描述，可一键发布到 YouTube Shorts、TikTok 和 Instagram Reels。语音识别用 faster-whisper / mlx-whisper，语言模型经 Ollama 本地运行 Qwen，全程在用户电脑上执行，无需账号或云服务。提供 Windows 安装包与 macOS 安装脚本。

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

- 本地 Whisper 语音识别与 Ollama 本地语言模型（Qwen）撰写标题与评分
- 读取游戏 HUD（Delta Force、League of Legends）保证击杀片段完整
- 一次发布到 YouTube Shorts、TikTok、Instagram Reels 三平台
- 11 种语言界面、识别与字幕，含中文

## 适用场景

- 直播结束后自动把 VOD 切成短视频并定时发布
- 游戏录屏自动识别击杀等多杀时刻生成切片
- 不想上传云端的隐私场景下本地处理视频

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Your stream in, ready-to-post Shorts out. Free, and 100% on your own PC.
> L36:  🔒 Free &amp; local Whisper, the language model, highlight detection and rendering run on your GPU or CPU. MIT-lice
> L81: |Language model|Ollama with Qwen 3.5 (4B / 9B, picked from your VRAM), structured JSON output|

## 星数曲线

```mermaid
xychart-beta
    title "utkualsir/sharkyclips 星数(近 15 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 2 --> 47
    line [5, 9, 15, 20, 23, 24, 28, 32, 37, 38, 40, 41, 42, 43, 44]
```

2026-11-16 5 → 2026-12-07 44（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `1a34dd251ba2` · [字段定义](../../DATASET.md)*
