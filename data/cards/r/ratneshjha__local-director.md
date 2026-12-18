# ratneshjha/local-director

⭐ 63 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ratneshjha/local-director) · 个人维护

**将故事转成分镜、静帧与 AI 视频片段的本地工具**

基于 Flask 的本地桌面应用（Windows，start.bat 启动，默认 http://127.0.0.1:7860）：读取故事并拆分为场景节拍，撰写台词（默认印地语，约 10 秒/片段上限），为角色与场景保持一致性（参考照片、年龄变体、服装计划），调用图像模型生成静帧，再通过 ComfyUI 的 MiniMax H3 视频工作流渲染片段并拼接成片。剧本写作可离线（Ollama）或用 Gemini / NVIDIA / OpenAI 兼容 API。依赖外部运行的 ComfyUI，包含默认视频工作流文件。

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

- 故事→节拍→台词→静帧→视频片段→成片的完整流程
- 角色/场景参考照片与服装计划保持跨场景一致
- 支持 Ollama 离线写作或 Gemini / OpenAI 兼容 API
- 继续镜头将上一片段末帧固定为起始帧

## 适用场景

- 把小说或故事脚本转成带分镜与静帧的短片
- 多角色剧情视频制作中保持人物形象一致
- 离线环境下用本地 LLM 生成剧本与分镜

## 场景标签

`图像生成` `视频生成` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: Turn a story into a storyboard, stills and AI video clips with ComfyUI and a local LLM.
> L20: Everything runs on your own PC. The writer can be Ollama (offline), Gemini, or any NVIDIA / OpenAI-compatible servi
> L24: - ComfyUI, running (default `http://127.0.0.1:8188`), with the workflows you want to use: a MiniMax H3 video workfl

## 星数曲线

```mermaid
xychart-beta
    title "ratneshjha/local-director 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-18"]
    y-axis "stars" 35 --> 65
    line [37, 63]
```

2026-12-17 37 → 2026-12-18 63（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `48a634578676` · [字段定义](../../DATASET.md)*
