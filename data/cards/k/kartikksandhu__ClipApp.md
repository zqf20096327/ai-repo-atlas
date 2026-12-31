# kartikksandhu/ClipApp

⭐ 18 · Python · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/kartikksandhu/ClipApp) · [官网](https://kartikksandhu.github.io/ClipApp/) · 个人维护

**本地 AI 帮创作者把长视频切成 9:16 短视频**

Windows 桌面应用：粘贴 YouTube/Kick 链接或本地视频，经下载→转录→分析→选段→渲染五阶段流水线，自动选取片段、裁剪 9:16、烧录逐词字幕与 hook，并生成 YouTube 标题/描述/标签。全部计算本地完成，不上传云端。按内存/GPU 自动推荐 Lite–High 四档模型分层，语音用 Whisper，片段分析与字幕翻译用本地 Ollama 的 Qwen 模型；支持场景感知人脸跟踪、六种字幕样式、NVENC/QSV/AMF 硬件编码。未签名安装包触发 SmartScreen 提示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五阶段本地流水线：下载→转录→分析→选段→渲染
- 按 RAM/GPU 自动推荐 Lite–High 四档模型分层
- Whisper 逐词字幕 + 本地 Ollama 翻译（西语/印地/法语等）
- 支持 NVENC/QSV/AMF 硬件编码与可选 CUDA 12 加速转录

## 适用场景

- 把播客/直播长视频切成可发布的 Shorts 与 Reels
- 批量处理链接队列并生成逐词字幕与 YouTube 元数据
- 直接从应用上传或排期 YouTube Shorts

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7: **Turn long videos into ready-to-post vertical clips — 100% locally on your PC.**
> L9: Paste a YouTube or Kick link (or drop a local video file) and ClipApp finds the best moments, crops them to 9:16, bu
> L41: You can switch tiers anytime in **Settings**. For **Basic** and above, ClipApp uses Ollama locally (automatically d

## 星数曲线

```mermaid
xychart-beta
    title "kartikksandhu/ClipApp 星数(近 6 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-20", "2026-12-25", "2026-12-28", "2026-12-31"]
    y-axis "stars" 9 --> 19
    line [10, 14, 15, 16, 18, 18]
```

2026-12-17 10 → 2026-12-31 18（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `3819a543fd32` · [字段定义](../../DATASET.md)*
