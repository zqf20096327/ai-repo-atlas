# guaardvark/guaardvark

⭐ 382 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/guaardvark/guaardvark) · [官网](https://guaardvark.com) · 个人维护

**自托管 AI 工作室：本地 GPU 上跑对话、RAG、代理与多媒体生成**

在用户自有 GPU 上本地运行的 AI 工作室：文件对话（pgvector 上的混合检索 RAG，带交叉编码器重排与来源引用）、控制真实 Ubuntu 桌面与浏览器的屏幕代理、各自工作树中并行运行并按依赖顺序合并的编码代理群、LoRA 训练，以及本地视频/图像/音乐/语音生成。通过 Ollama 与 ComfyUI 接入模型，内置 MCP 服务器供 Claude Code、Cursor 等编码代理驱动，外联路径集中在 egress.json 声明且默认关闭。Linux 提供安装脚本，另支持 WSL2、Docker、Apple Silicon 与 PyPI CLI；屏幕代理仅限 Linux。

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

- 本地 RAG：关键词+向量混合检索、重排序、带出处引用与检索过程展示
- 内置 MCP 服务器与 16 个代理技能，可被 Claude Code/Cursor 等外部编码代理驱动
- 15 个本地视频模型、8 个图像模型、音乐与语音生成，单卡 16 GB 覆盖大部分模型
- GPU 编排器统一分配 VRAM，渲染与语言模型互不争抢

## 适用场景

- 在本地对自己的文档建知识库并提问，答案带来源引用
- 让屏幕代理在隔离桌面和浏览器中代为操作并留全程记录
- 用自有照片训练角色 LoRA，生成风格一致的视频与音乐作品
- 通过 Claude Code 或本地 Ollama 模型并行跑多个编码代理做重构

## 场景标签

`RAG` `编码 Agent` `GUI 自动化` `图像生成` · 领域:效率与自动化

## 证据(README 行号)

> L5: **The self-hosted AI studio.** Chat with your own files, hand tasks to agents that use a real desktop and browser, r
> L20: - **It runs on your machine.** Language models, retrieval, agents and every generator run on your own hardware, thr
> L22: - **Your coding agent can drive it.** A built-in MCP server, sixteen agent skills and plugins for Claude Code, Grok

## 星数曲线

```mermaid
xychart-beta
    title "guaardvark/guaardvark 星数(近 23 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 272 --> 392
    line [295, 296, 282, 308, 313, 317, 320, 321, 325, 330, 331, 339, 352, 354, 356, 362, 365, 367, 370, 373, 377, 381, 382]
```

2026-11-01 295 → 2026-12-04 382（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `fa0cc0cf20f4` · [字段定义](../../DATASET.md)*
