# nodetool-ai/nodetool

⭐ 723 · TypeScript · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/nodetool-ai/nodetool) · [官网](https://nodetool.ai/) · 组织维护 · 中文 README

**面向创作者的开源 AI 创作工作室：从一句话生成影片并可在节点工作流中重做每个镜头**

NodeTool 是桌面端（macOS/Windows/Linux）的开源创意工作室，围绕影片制作流程组织：从一句话生成节拍表、角色实体、分镜静帧，到时间线上剪辑成片；每个镜头可单独重生成，其余剪辑保持不变。底层是带类型端口的节点图工作流，覆盖图像、视频、音频、文本多模态。内置 Agent 可通过自然语言操作七个编辑器、构建并校验工作流，工具集通过 MCP 暴露给外部 Agent。模型运行方式：用 ChatGPT/Claude/Gemini 订阅登录、自备 provider key 按原价付费，或在本机运行开放权重模型。另有 alpha 阶段的 NodeTool Cloud。许可为 AGPL-3.0。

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

- 一句话生成完整短片：脚本、分镜、片段生成与时间线剪辑
- 七个共享项目的编辑器：分镜、脚本、时间线、草图、3D、游戏、节点图
- Agent 以工具形式操作编辑器，工具集经 MCP 暴露给 Claude Desktop/Claude Code/Codex
- 本地运行开放权重模型（Ollama、MLX、GGUF），或用自有 key 按列表价调用 provider

## 适用场景

- 从一句话脚本生成分镜并剪出短片
- 把可复用的工作流保存下来批量生成广告变体
- 用自有 API key 或本地模型控制生成成本
- 通过 MCP 让外部 Agent 驱动工作室操作

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L13: **The open-source AI studio you actually control.** Storyboard, generate, and
> L257: |**Every major provider**|OpenAI, Anthropic, Gemini, FAL, KIE, Replicate, ElevenLabs, HuggingFace, plus generated 
> L262: |**Custom nodes**|Extend in TypeScript or Python.|

## 星数曲线

```mermaid
xychart-beta
    title "nodetool-ai/nodetool 星数(近 24 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 638 --> 730
    line [645, 648, 649, 652, 655, 659, 664, 666, 669, 673, 674, 677, 678, 681, 686, 694, 697, 698, 699, 702, 705, 707, 716, 723]
```

2026-11-20 645 → 2026-12-19 723（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `39165122b41a` · [字段定义](../../DATASET.md)*
