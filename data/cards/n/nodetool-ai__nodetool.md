# nodetool-ai/nodetool

⭐ 726 · TypeScript · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/nodetool-ai/nodetool) · [官网](https://nodetool.ai/) · 组织维护 · 中文 README

**开源创意 AI 工作室：分镜、生成、剪辑影片的可控节点工作流**

NodeTool 是面向影视/创意内容制作的桌面应用（macOS/Windows/Linux，另有 alpha 云版），围绕分镜、脚本、时间线、草图、3D、游戏与节点图七个编辑器组织一个项目。核心机制：每条镜头以静态图定稿后再生成视频，工作流绑定时间线片段，改输入即标记片段过期；agent 以自然语言编辑项目，各编辑器把操作暴露为工具，并可通过 MCP 由 Claude Desktop/Claude Code/Codex 驱动。模型走用户自己的 API key（按官方价）或本地运行（Ollama/MLX/GGUF），许可为 AGPL-3.0。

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

- 七个编辑器共享一个项目：分镜、脚本、时间线、草图、3D、游戏、节点图
- agent 将编辑器操作暴露为工具，可用自然语言构建/修复工作流，经 MCP 可由 Claude Desktop 等驱动
- 工作流绑定时间线片段，仅重生成过期镜头，其余剪辑保持不变
- 支持自有 API key 按官方价计费，或本地运行 Ollama/MLX/GGUF 开源权重

## 适用场景

- 分镜到成片一条龙制作短片/广告
- 只重做某一镜头而不影响已定稿剪辑
- 用节点图保存可复用的生成流水线跑批量变体
- 自托管运行工作流并租用 GPU worker

## 场景标签

`工作流自动化` `图像生成` `视频生成` · 领域:效率与自动化

## 证据(README 行号)

> L13: **The open-source AI studio you actually control.** Storyboard, generate, and
> L120: Seven editors share one project: storyboard, script, timeline, sketch, 3D,
> L257: |**Every major provider**|OpenAI, Anthropic, Gemini, FAL, KIE, Replicate, ElevenLabs, HuggingFace, plus generated 

## 星数曲线

```mermaid
xychart-beta
    title "nodetool-ai/nodetool 星数(近 24 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 641 --> 733
    line [648, 649, 652, 655, 659, 664, 666, 669, 673, 674, 677, 678, 681, 686, 694, 697, 698, 699, 702, 705, 707, 716, 723, 726]
```

2026-11-21 648 → 2026-12-20 726（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `c0b965e4ead8` · [字段定义](../../DATASET.md)*
