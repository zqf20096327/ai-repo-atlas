# ratneshjha/local-director

⭐ 66 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ratneshjha/local-director) · 个人维护

**把故事变成分镜、静帧与 AI 视频片段的本地工作流工具**

一个基于 Flask 的本地 Web 应用（浏览器访问 127.0.0.1:7860）：读取用户故事，用本地或 API 的 LLM 拆分场景、撰写对话（默认印地语，限制在单片段约 10 秒语速内）、生成图像提示词与镜头规划（机位、景别、走位、服装计划）。静帧由 Qwen-Image、P-H3 或 Ideogram 生成，视频片段经 ComfyUI 中的 MiniMax H3 工作流渲染后拼接成片。角色与场景照片用于保持人物一致性，支持导出 .edl 时间线供 DaVinci Resolve 使用。需 ComfyUI 在本机运行。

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

- 故事→节拍→对话→静帧→视频片段→成片的完整流程
- 角色照片、合照引用与服装计划保持人物一致性
- 支持 Qwen-Image / P-H3 / Ideogram 三种静帧生成模型
- 导出 .edl 时间线与 shotlist.csv 供 DaVinci Resolve 剪辑

## 适用场景

- 把自己的故事脚本制作成分镜与 AI 视频短片
- 需要角色形象跨场景一致的家庭短片或动画项目
- 导出带镜头表的剪辑素材交给 DaVinci Resolve 后期

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Turn a story into a storyboard, stills and AI video clips with ComfyUI and a local LLM.
> L5: Your story -> beats -> dialogue -> stills -> MiniMax H3 clips in ComfyUI -> one finished film.
> L18: Everything runs on your own PC. The writer can be Ollama (offline), Gemini, or any NVIDIA / OpenAI-compatible servi

## 星数曲线

```mermaid
xychart-beta
    title "ratneshjha/local-director 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 35 --> 68
    line [37, 63, 66]
```

2026-12-17 37 → 2026-12-19 66（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5b9aaf1c38b4` · [字段定义](../../DATASET.md)*
