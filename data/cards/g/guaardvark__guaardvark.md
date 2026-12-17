# guaardvark/guaardvark

⭐ 414 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/guaardvark/guaardvark) · [官网](https://guaardvark.com) · 个人维护

**自托管 AI 工作室：本地 GPU 上跑聊天、RAG、代理与多模态生成**

在用户自己的 GPU 上本地运行的一站式 AI 工作室：本地文件 RAG（pgvector、混合检索、交叉编码器重排、来源引用）、操作真实桌面与浏览器的屏幕代理、并行编码代理群、LoRA 训练，以及本地视频、图像、音乐与语音生成。内置 MCP 服务器（50+ 工具）与 17 个 agent skills，可接入 Claude Code、Cursor 等编码代理；GPU 编排器在任务间分配显存。出站访问默认关闭并集中声明于 egress.json，无遥测。通过安装脚本、Docker、WSL2 或 PyPI CLI 运行。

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

- 本地 RAG：关键词+向量混合检索、交叉编码器重排、页级引用与检索过程可查看
- 内置 MCP 服务器与 17 个 agent skills，供 Claude Code/Cursor 等代理调用全部流程
- 15 个本地视频模型、多款图像模型、音乐/语音生成与 LoRA 角色训练
- GPU 编排器分配显存，单张 16 GB NVIDIA 卡可运行整个工作室

## 适用场景

- 在自己机器上与本地文档问答且不外传数据
- 让编码代理通过 MCP 直接生成图片、视频或训练 LoRA
- 无云 API 费用地本地生成视频、图像、音乐与语音
- 并行运行多个编码代理完成重构任务

## 场景标签

`RAG` `编码 Agent` `GUI 自动化` `图像生成` · 领域:效率与自动化

## 证据(README 行号)

> L5: **The self-hosted AI studio.** Chat with your own files, hand tasks to agents that use a real desktop and browser, r
> L26: - **It runs on your machine.** Language models, retrieval, agents and every generator run on your own hardware, thr
> L28: - **Your coding agent can drive it.** A built-in MCP server, 17 agent skills and plugins for Claude Code, Grok Buil

## 星数曲线

```mermaid
xychart-beta
    title "guaardvark/guaardvark 星数(近 24 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 317 --> 422
    line [325, 330, 331, 339, 352, 354, 356, 362, 365, 367, 370, 373, 377, 381, 382, 386, 388, 395, 402, 403, 406, 411, 412, 414]
```

2026-11-18 325 → 2026-12-17 414（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f0823d45a432` · [字段定义](../../DATASET.md)*
