# guaardvark/guaardvark

⭐ 429 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/guaardvark/guaardvark) · [官网](https://guaardvark.com) · 个人维护

**自托管本地 GPU 的 AI 工作室：文件问答、agent 与媒体生成**

面向想在自己硬件上运行 AI 的用户：通过 Ollama、ComfyUI 与自带 GPU 服务，在本地运行语言模型、RAG、屏幕/浏览器 agent、并行编码 agent 群（各自 git worktree），以及视频、图像、音乐、语音生成与 LoRA 训练。内置 MCP 服务器（50+ 工具、31 个 agent skills）供 Claude Code、Cursor 等 agent 调用；提供 Android 手机端远程提交任务。按 GPU 档位（8/16/24 GB、AMD ROCm、无 GPU）分级可用功能，出站连接集中在 egress.json 声明，无遥测。安装走 install.sh 或 Docker/PyPI CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 RAG：pgvector 混合检索、cross-encoder 重排、页级引用
- MCP 双向：服务器接外部编码 agent，客户端调用其他服务器工具
- 15 个本地视频模型、8 个图像模型、LoRA 训练与 GPU 编排
- 屏幕 agent 使用带视觉模型的独立 Ubuntu 桌面与真实浏览器

## 适用场景

- 在自己电脑上与本地文档问答并保留出处引用
- 让编码 agent 用自然语言生成音乐视频或训练 LoRA
- 用一台 16 GB 显卡跑完整套本地图像/视频/语音生成
- 手机远程向家里 GPU 提交生成任务并监控进度

## 场景标签

`多智能体` `GUI 自动化` `编码 Agent` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The self-hosted AI studio.** Chat with your own files, hand tasks to agents that use a real desktop and browser, r
> L27: - **It runs on your machine.** Language models, retrieval, agents and every generator run on your own hardware, thr
> L46: Guaardvark serves more than 50 tools over MCP and ships 31 agent skills, so the agent you already code with can ask

## 星数曲线

```mermaid
xychart-beta
    title "guaardvark/guaardvark 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 347 --> 436
    line [354, 356, 362, 365, 367, 370, 373, 377, 381, 382, 386, 388, 395, 402, 403, 406, 411, 412, 414, 421, 424, 427, 429, 429]
```

2026-11-24 354 → 2026-12-23 429（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7eeb79d1d6eb` · [字段定义](../../DATASET.md)*
