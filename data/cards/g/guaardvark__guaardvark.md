# guaardvark/guaardvark

⭐ 388 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/guaardvark/guaardvark) · [官网](https://guaardvark.com) · 个人维护

**自托管本地 AI 工作室：在自己 GPU 上跑 RAG、Agent 与多模态生成**

Guaardvark 是一个自托管 AI 工作室，在用户自己的 GPU 上运行语言模型、检索、Agent 及视频/图像/音乐/语音生成器，无需云 API key。核心机制包括：基于 pgvector 的本地 RAG（混合检索+cross-encoder 重排+来源引用）、操控真实 Ubuntu 桌面的屏幕 Agent、各自隔离 git worktree 的并行编码 Agent、LoRA 训练、内置 MCP server 及 Claude Code 等插件，以及 GPU 编排器避免 VRAM 冲突。README 明确单张 16 GB NVIDIA 卡可运行除两个较大 MiniMax H3 构建之外的全部模型；屏幕 Agent 仅限 Linux，遥测默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 pgvector 的本地 RAG：混合检索、重排、来源引用与检索轨迹展示
- 屏幕/浏览器 Agent 在隔离 Ubuntu 桌面上以视觉模型闭环点击操作
- 并行编码 Agent swarm，各自 git worktree 隔离并按依赖顺序合并
- 内置 MCP server 与插件，接入 Claude Code、Cursor、Codex、Gemini CLI 等

## 适用场景

- 在本地 GPU 上与自己的文档知识库问答并核验引用
- 让 Agent 在隔离桌面上执行浏览器自动化任务
- 并行启动多个编码 Agent 处理重构任务
- 在本地训练角色 LoRA 并生成图像/视频/音乐

## 场景标签

`RAG` `文档问答` `GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **The self-hosted AI studio.** Chat with your own files, hand tasks to agents that use a real desktop and browser, r
> L50: - **Chat with your own files.** Local RAG on pgvector: keyword and vector search fused per query, cross-encoder rer
> L52: - **Agents on a real desktop.** Screen agents get an Ubuntu desktop of their own, see it with a vision model, click

## 星数曲线

```mermaid
xychart-beta
    title "guaardvark/guaardvark 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 272 --> 398
    line [282, 308, 313, 317, 320, 321, 325, 330, 331, 339, 352, 354, 356, 362, 365, 367, 370, 373, 377, 381, 382, 386, 388, 388]
```

2026-11-07 282 → 2026-12-07 388（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `0aac4b2436e2` · [字段定义](../../DATASET.md)*
