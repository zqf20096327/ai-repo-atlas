# guaardvark/guaardvark

⭐ 427 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/guaardvark/guaardvark) · [官网](https://guaardvark.com) · 个人维护

**自托管本地 AI 工作室：文件对话、多模态生成与 Agent 全在自有 GPU 运行**

一个完全本地运行的自托管 AI 工作室：在自有 GPU 上运行语言模型、RAG、桌面/浏览器 Agent、编码 Agent 集群、LoRA 训练，以及视频、图像、音乐、语音生成。通过 Ollama、ComfyUI 与自有 GPU 服务提供模型；内置 MCP 服务器（50+ 工具）、31 个 agent 技能，可被 Claude Code、Cursor 等编码 Agent 调用。按显卡显存分级给出能力矩阵：无 GPU 也可运行聊天/RAG/MCP，16 GB NVIDIA 可跑全部图像与多数视频模型；AMD 经 ROCm 镜像支持。默认无遥测，出站路径集中在 egress.json 声明。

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

- 本地 RAG：pgvector 混合检索、交叉编码器重排、页级引用
- MCP 服务器（50+ 工具）与 31 个 agent 技能，接入 Claude Code/Cursor/Gemini CLI 等
- 15 个本地视频模型（Wan 2.2、LTX、HunyuanVideo 等）与多款图像模型
- 三级路由（Reflex/Instinct/Deliberation）与 GPU 编排器按任务分配显存

## 适用场景

- 在自己的电脑上与本地文档对话并追溯引用来源
- 不使用云 API key 在本地生成视频、图像、音乐与语音
- 让编码 Agent 通过 MCP 直接调用本地图像/视频/LoRA 能力
- 在自己设备上运行屏幕/浏览器自动化 Agent

## 场景标签

`RAG` `编码 Agent` `图像生成` `视频生成` · 领域:编码与开发

## 证据(README 行号)

> L5: **The self-hosted AI studio.** Chat with your own files, hand tasks to agents that use a real desktop and browser, r
> L26: - **It runs on your machine.** Language models, retrieval, agents and every generator run on your own hardware, thr
> L27: - **One 16 GB card runs the whole studio.** Every image model and every video model except the two larger MiniMax H

## 星数曲线

```mermaid
xychart-beta
    title "guaardvark/guaardvark 星数(近 24 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 322 --> 433
    line [331, 339, 352, 354, 356, 362, 365, 367, 370, 373, 377, 381, 382, 386, 388, 395, 402, 403, 406, 411, 412, 414, 421, 424]
```

2026-11-20 331 → 2026-12-19 424（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d01707fea395` · [字段定义](../../DATASET.md)*
