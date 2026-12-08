# nodetool-ai/nodetool

⭐ 681 · TypeScript · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/nodetool-ai/nodetool) · [官网](https://nodetool.ai/) · 组织维护

**面向创作者的开源 AI 工作室：分镜、生成并剪辑视频**

NodeTool 是一个开源创意工作室，覆盖从一句话生成短片到节点工作流的完整流程：agent 生成剧本大纲、角色设计与分镜静帧，经用户批准后生成视频片段并在时间线上剪辑。七个编辑器（分镜、剧本、时间线、草图、3D、游戏、节点图）共享一个项目；agent 通过 MCP 暴露工具，可由 Claude Desktop/Claude Code/Codex 驱动。模型通过自有 API key 按原价调用，或用 Ollama/MLX/GGUF 本地运行；macOS/Windows/Linux 提供安装包，另有 Docker 自托管与 alpha 版 Cloud。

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

- 一句话生成剧本、分镜静帧与成片，逐镜头单独重做
- 节点图工作流：类型化端口、实时预览、支持导入 ComfyUI 工作流
- MCP 工具带可被 Claude Desktop、Claude Code、Codex 驱动
- 支持自有 provider key 按原价付费，或 Ollama/MLX/GGUF 本地运行模型

## 适用场景

- 从一句话生成带分镜与配音的短片或广告
- 把跑通的工作流保存下来批量生成变体
- 用自有 API key 或本地硬件替代托管平台的积分计费
- 通过 MCP 让外部 agent 操作工作室工具

## 场景标签

`工作流自动化` `图像生成` `视频生成` `图像视频处理` · 领域:效率与自动化

## 证据(README 行号)

> L13: **The open-source AI studio you actually control.** Storyboard, generate, and
> L257: |**Every major provider**|OpenAI, Anthropic, Gemini, FAL, KIE, Replicate, ElevenLabs, HuggingFace, plus generated 

## 星数曲线

```mermaid
xychart-beta
    title "nodetool-ai/nodetool 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 611 --> 687
    line [617, 627, 628, 630, 633, 635, 637, 640, 643, 644, 645, 648, 649, 652, 655, 659, 664, 666, 669, 673, 674, 677, 678, 681, 681]
```

2026-11-08 617 → 2026-12-08 681（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `de4ca30d44d2` · [字段定义](../../DATASET.md)*
