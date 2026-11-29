# guaardvark/guaardvark

⭐ 370 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/guaardvark/guaardvark) · [官网](https://guaardvark.com) · 个人维护

**自托管 AI 工作室：本地 GPU 上跑 RAG、代理与媒体生成**

在自有 GPU 上运行的自托管 AI 工作室：本地 RAG 问答（pgvector 混合检索、交叉编码器重排、来源引用）、使用真实 Ubuntu 桌面与浏览器的屏幕代理、并行编码代理群、LoRA 训练，以及视频/图像/音乐/语音生成。通过 Ollama 与 ComfyUI 等本地运行时执行，无云 API key 与遥测；内置 MCP 服务器供 Claude Code、Cursor 等编码代理调用。Linux 脚本安装，另有 Docker、WSL2、Apple Silicon 与 PyPI CLI 途径。屏幕代理仅限 Linux。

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

- 本地 RAG：pgvector 混合检索、重排序与带出处的引用
- 屏幕代理控制隔离的 Ubuntu 桌面，经视觉模型闭环点击
- 13 个本地视频模型、8 个图像模型与 LoRA 训练
- 内置 MCP 服务器，可被 Claude Code/Cursor 等代理驱动

## 适用场景

- 在本地 GPU 上与自己的文档问答并追溯出处
- 让代理在隔离桌面上操作浏览器完成任务
- 用自己的照片训练角色 LoRA 并生成图像视频
- 多代理并行处理代码重构任务

## 场景标签

`RAG` `文档问答` `GUI 自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L5: **The self-hosted AI studio.** Chat with your own files, hand tasks to agents that use a real desktop and browser, r
> L20: - **It runs on your machine.** Language models, retrieval, agents and every generator run on your own hardware, thr
> L50: - **Chat with your own files.** Local RAG on pgvector: keyword and vector search fused per query, cross-encoder rer

## 星数曲线

```mermaid
xychart-beta
    title "guaardvark/guaardvark 星数(近 24 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 274 --> 378
    line [288, 290, 292, 293, 294, 295, 296, 282, 308, 313, 317, 320, 321, 325, 330, 331, 339, 352, 354, 356, 362, 365, 367, 370]
```

2026-10-27 288 → 2026-11-29 370（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `81e22e84a4f3` · [字段定义](../../DATASET.md)*
