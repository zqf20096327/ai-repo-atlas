# AbdulSamad94/clipsmith

⭐ 54 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/AbdulSamad94/clipsmith) · 个人维护

**本地离线把长 YouTube 视频切成带字幕短视频的工具**

开源视频切片工具：输入 YouTube 链接或视频文件，下载后用本地模型（经 Ollama 运行 Qwen）挑选 30–60 秒片段并给出评分、标题、话题标签，按说话人脸追踪裁成 9:16 竖屏，逐词渲染动画字幕并导出 MP4，可直发或定时发布到 YouTube。无需 API key 与 GPU，在 4 核笔记本 CPU 上运行，视频不离开本机；也可改配 Gemini/Claude 云端模型或纯规则评分。已声明的主要限制：小模型生成标题可能出错、人脸追踪仅支持正面脸、仅内置 YouTube 发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地模型挑选片段并生成标题、hook、字幕与 hashtags，无需 API key
- 按说话人脸追踪裁剪 9:16，支持播客双人脸上下排布模式
- 逐词动画字幕提供多种样式，带实时预览
- 支持 Docker 部署，可配置 Gemini/Claude 或纯规则评分

## 适用场景

- 把长视频批量切成可发布的竖屏短视频
- 本地离线处理视频、内容不出本机
- 切片后一键或定时发布到 YouTube

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L13: Paste a YouTube link. Clipsmith finds the best 30–60 second moments, crops them to vertical 9:16 around the speaker
> L16: - **Runs offline.** Moment picking uses a local AI model (Qwen via Ollama). No API key, no account, your videos nev
> L42: 1. **Downloads** the video and YouTube's captions (or transcribes the audio with Whisper if there are none).

## 星数曲线

```mermaid
xychart-beta
    title "AbdulSamad94/clipsmith 星数(近 19 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 17 --> 57
    line [20, 22, 25, 26, 32, 33, 37, 38, 40, 41, 43, 44, 46, 47, 50, 51, 53, 54, 54]
```

2026-11-21 20 → 2026-12-20 54（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f1cd7ca0b977` · [字段定义](../../DATASET.md)*
