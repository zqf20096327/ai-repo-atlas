# guaardvark/guaardvark

⭐ 373 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/guaardvark/guaardvark) · [官网](https://guaardvark.com) · 个人维护

**自托管本地 AI 工作室：RAG、桌面 Agent、代码群、媒体生成跑在自己 GPU 上**

面向想在本地 GPU 上运行完整 AI 工作流的用户：本地 RAG 问答（pgvector 混合检索、重排、引用出处）、控制真实 Ubuntu 桌面与浏览器的屏幕 Agent、各自运行于独立 git worktree 的并行编码 Agent 群、LoRA 训练及本地视频/图像/音乐/语音生成。通过 Ollama 与 ComfyUI 运行模型，内置 MCP server 供 Claude Code、Cursor 等外部 Agent 调用，提供 GPU 编排器分配显存。出站访问默认关闭并在 egress.json 中声明，无遥测。Linux 安装脚本一条命令完成，另有 WSL2/Docker/macOS Apple Silicon/PyPI CLI 等途径。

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

- 本地 RAG：pgvector 混合检索、cross-encoder 重排、带出处的引用与检索 trace
- 内置 MCP server 与 16 个 agent 技能，可被 Claude Code/Cursor/Gemini CLI 等驱动
- 屏幕 Agent 在隔离的 Ubuntu 桌面（Xvfb+XFCE）中闭环点击操作
- 15 个本地视频模型、8 个图像模型、LoRA 训练与音乐/语音生成，单一 16 GB 卡可运行

## 适用场景

- 在本地 GPU 上与自己的文档知识库对话并核验引用出处
- 让 Agent 在真实桌面和浏览器里代为操作并逐步审计其行为
- 并行运行多个编码 Agent 完成重构类任务
- 本地训练角色 LoRA 并生成图片、视频、音乐与配音

## 场景标签

`RAG` `编码 Agent` `GUI 自动化` `图像生成` · 领域:效率与自动化

## 证据(README 行号)

> L5: **The self-hosted AI studio.** Chat with your own files, hand tasks to agents that use a real desktop and browser, r
> L20: - **It runs on your machine.** Language models, retrieval, agents and every generator run on your own hardware, thr
> L22: - **Your coding agent can drive it.** A built-in MCP server, sixteen agent skills and plugins for Claude Code, Grok

## 星数曲线

```mermaid
xychart-beta
    title "guaardvark/guaardvark 星数(近 24 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 273 --> 382
    line [290, 292, 293, 294, 295, 296, 282, 308, 313, 317, 320, 321, 325, 330, 331, 339, 352, 354, 356, 362, 365, 367, 370, 373]
```

2026-10-28 290 → 2026-11-30 373（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `7fce5abe76d7` · [字段定义](../../DATASET.md)*
