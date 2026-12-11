# guaardvark/guaardvark

⭐ 402 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/guaardvark/guaardvark) · [官网](https://guaardvark.com) · 个人维护

**自托管 AI 工作室：本机 GPU 上跑聊天、RAG、代理与多媒体生成**

在用户自有 GPU 上本地运行的一体化 AI 工作室：基于 pgvector 的本地 RAG（关键词+向量混合检索、交叉编码器重排、来源引用）、控制真实 Ubuntu 桌面与浏览器的屏幕代理、各自 git worktree 隔离的并行编码代理群、15 个本地视频模型与图像/音乐/语音生成、LoRA 训练。内置 MCP 服务器与插件，可被 Claude Code、Cursor 等编码代理驱动。GPU 编排器在同一张卡上调度各任务；默认无遥测，出站路径需在 egress.json 声明开启。屏幕代理仅限 Linux。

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

- 本地 RAG：pgvector 混合检索、交叉编码器重排、分块与来源引用可追溯
- 屏幕代理控制隔离的 Ubuntu 桌面，视觉模型单次推理输出点击坐标，闭环瞄准
- 并行编码代理群：每个任务独立 git worktree，按依赖顺序合并
- 15 个本地视频模型与 LoRA 训练，单张 16 GB NVIDIA 卡运行全套（除两个较大 MiniMax H3 构建）

## 适用场景

- 在本地 GPU 上与自己的文档知识库问答并查看检索依据
- 让代理在隔离桌面/浏览器里代为完成页面操作任务
- 并行运行多个编码代理重构代码并自动合并
- 本地生成视频、图像、音乐与语音并训练角色 LoRA

## 场景标签

`多智能体` `GUI 自动化` `浏览器自动化` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The self-hosted AI studio.** Chat with your own files, hand tasks to agents that use a real desktop and browser, r
> L20: - **It runs on your machine.** Language models, retrieval, agents and every generator run on your own hardware, thr

## 星数曲线

```mermaid
xychart-beta
    title "guaardvark/guaardvark 星数(近 23 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 309 --> 410
    line [317, 320, 321, 325, 330, 331, 339, 352, 354, 356, 362, 365, 367, 370, 373, 377, 381, 382, 386, 388, 395, 402, 402]
```

2026-11-12 317 → 2026-12-11 402（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `abead4a3f74e` · [字段定义](../../DATASET.md)*
