# nodetool-ai/nodetool

⭐ 678 · TypeScript · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/nodetool-ai/nodetool) · [官网](https://nodetool.ai/) · 组织维护 · 中文 README

**面向创作者的开源 AI 影片工作室，用节点工作流生成并剪辑视频**

NodeTool 是一个开源（AGPL-3.0）的桌面 AI 工作室，覆盖 macOS/Windows/Linux。用户从一句话生成故事节拍、分镜静帧、视频片段并在时间线上剪辑；Agent 可通过自然语言搭建工作流、改写分镜、配音、修补失败步骤，各编辑器将操作暴露为工具。项目底层是节点图：拖入类型化端口连接图像/视频/音频/文本模型，工作流可复用和批量运行。模型可通过自有 API key 按列表价付费、登录 ChatGPT/Claude/Gemini 订阅计划使用，或在本机硬件运行开放权重模型（Ollama/MLX/GGUF）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七个共享项目的编辑器：分镜、剧本、时间线、画板、3D、游戏、节点图
- Agent 将编辑器操作暴露为 MCP 工具，可由 Claude Desktop/Claude Code/Codex 驱动
- 支持自有 API key、订阅计划登录或本地开放权重模型（Ollama/MLX/GGUF）
- 提供 Docker 自托管、RunPod/Vast GPU worker 扩展

## 适用场景

- 从一句话生成短片并逐镜头分镜、配音、剪辑
- 保存可复用的工作流批量生成视频变体
- 在分层画板上绑定模型进行局部生成与修补
- 构建 2D/3D 小游戏并导出独立网页播放器

## 场景标签

`工作流自动化` `视频生成` `图像生成` `图像视频处理` · 领域:效率与自动化

## 证据(README 行号)

> L13: **The open-source AI studio you actually control.** Storyboard, generate, and
> L26: One sentence becomes a short film. The agent outlines the story, designs the
> L257: |**Every major provider**|OpenAI, Anthropic, Gemini, FAL, KIE, Replicate, ElevenLabs, HuggingFace, plus generated 

## 星数曲线

```mermaid
xychart-beta
    title "nodetool-ai/nodetool 星数(近 24 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06"]
    y-axis "stars" 578 --> 687
    line [587, 617, 627, 628, 630, 633, 635, 637, 640, 643, 644, 645, 648, 649, 652, 655, 659, 664, 666, 669, 673, 674, 677, 678]
```

2026-11-06 587 → 2026-12-06 678（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `6299592dece5` · [字段定义](../../DATASET.md)*
