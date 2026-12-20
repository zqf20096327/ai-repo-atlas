# ratneshjha/local-director

⭐ 67 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ratneshjha/local-director) · 个人维护 · 中文 README

**把故事变成分镜、静帧与 AI 视频片段的本地工具**

一个在本地 PC 运行的 Flask 应用（浏览器访问 127.0.0.1:7860），流程为：故事拆分为场景节拍→生成分镜与对白→用 Qwen-Image/P-H3/Ideogram 生成静帧→在 ComfyUI 中用 MiniMax H3 工作流生成视频片段并拼接成片。文本部分可由 Ollama（离线）、Gemini 或 NVIDIA/OpenAI 兼容服务驱动；含角色一致性（照片参考、服装计划）、180 度轴线调度、导演 pass 选镜头、字幕 .srt 输出，并可导出 EDL 与剪辑清单供 DaVinci Resolve 使用。依赖已运行的 ComfyUI 与所选 writer 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 故事→节拍→对白→静帧→视频片段→成片的完整流水线
- Writer 后端可选 Ollama（离线）、Gemini 或 NVIDIA/OpenAI 兼容服务
- 静帧模型可选 Qwen-Image 2.1、P-H3 或 Ideogram（JSON 提示词）
- 导出 .edl、shotlist.csv 与片段供 DaVinci Resolve 剪辑

## 适用场景

- 把一段小说或剧本自动做成带分镜的短片
- 离线环境下用 Ollama + ComfyUI 生成 AI 影片
- 生成带 EDL 与镜头清单的素材，导入 DaVinci Resolve 继续剪辑

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Turn a story into a storyboard, stills and AI video clips with ComfyUI and a local LLM. Current version: **v7p**.
> L21: Everything runs on your own PC. The writer can be Ollama (offline), Gemini, or any NVIDIA / OpenAI-compatible servi

## 星数曲线

```mermaid
xychart-beta
    title "ratneshjha/local-director 星数(近 4 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 34 --> 70
    line [37, 63, 66, 67]
```

2026-12-17 37 → 2026-12-20 67（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ecf174dd0426` · [字段定义](../../DATASET.md)*
