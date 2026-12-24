# nodetool-ai/nodetool

⭐ 745 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/nodetool-ai/nodetool) · [官网](https://nodetool.ai/) · 组织维护 · 中文 README

**面向创作者的开源 AI 工作室：Agent 驱动影片与节点工作流**

NodeTool 是一个开源（AGPL-3.0）的创意工作室桌面应用，覆盖 macOS/Windows/Linux，用户通过简报让 agent 写脚本、分镜、剪辑多轨时间线，或在节点画布上手动搭建图像/视频/音频/文本工作流。七个编辑器（分镜、脚本、时间线、草图、3D、游戏、节点图）共享一个项目，每个编辑器的操作以工具形式暴露给 agent；agent 由 planner 生成 DAG 步骤并行执行，每次 LLM 调用输出 OpenTelemetry span 记录 token 与成本。可使用 ChatGPT/Claude/Google 订阅登录运行，或自备 provider key，或在本地硬件运行开放权重模型。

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

- Agent 以自然语言编辑项目，各编辑器操作以工具形式暴露，工具带经 MCP 供 Claude Desktop/Claude Code/Codex 驱动
- 节点图工作流支持类型化端口、实时输出、ComfyUI 工作流导入与 TypeScript/Python 自定义节点
- 分镜支持单镜头 video-to-video 重生成、实体描述符保持角色一致、时间线剪辑与镜头绑定
- 开放权重本地运行：Ollama、MLX（Apple Silicon）、GGUF；内置向量存储做文档检索

## 适用场景

- 用一段简报生成带分镜、配音、多轨时间线的短片
- 把可复用的生成流程保存为节点工作流批量产出素材
- 通过 MCP 让外部 agent（Claude Code/Codex）操作工作室

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L13: **The open-source AI studio you actually control.** Hand the agent a brief. It
> L52: Tell the agent what to change in plain words. It edits the project, and you can
> L121: Seven editors share one project: storyboard, script, timeline, sketch, 3D,

## 星数曲线

```mermaid
xychart-beta
    title "nodetool-ai/nodetool 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 647 --> 748
    line [655, 659, 664, 666, 669, 673, 674, 677, 678, 681, 686, 694, 697, 698, 699, 702, 705, 707, 716, 723, 726, 729, 732, 739, 740]
```

2026-11-25 655 → 2026-12-24 740（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `40d5f1e48708` · [字段定义](../../DATASET.md)*
