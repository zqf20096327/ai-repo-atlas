# guaardvark/guaardvark

⭐ 424 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/guaardvark/guaardvark) · [官网](https://guaardvark.com) · 个人维护

**自托管 AI 工作室：本地 GPU 上跑 RAG、多模态生成与 agent**

以 MIT 许可发布的自托管 AI 工作室，在本机 GPU 上运行语言模型、检索、桌面/浏览器 agent 与图像、视频、音乐、语音生成，无遥测、无云端 API key。内置 MCP 服务器与 17 个 agent 技能，可被 Claude Code、Cursor 等编码 agent 调用。按显存分档给出能力表：16 GB NVIDIA 显卡可运行除两个较大模型外的全部功能，AMD 走 ROCm 镜像，无 NVIDIA 卡时仍支持聊天、RAG、语音与 MCP。安装经 install.sh 脚本克隆仓库运行，也支持 WSL2、Docker、Apple Silicon 与 PyPI CLI。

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

- 本地 RAG：pgvector 混合检索、交叉编码器重排、页级引用与可检视的检索轨迹
- 内置 MCP 服务器与 17 个 agent 技能，接入 Claude Code、Cursor 等编码 agent
- 15 个本地视频模型、多款图像模型、LoRA 训练与音乐/语音生成
- GPU 编排器按任务分配显存，16 GB 显卡即可运行整个工作室

## 适用场景

- 在本机与自己的文档问答，答案带文件与页码出处
- 用已有的编码 agent 通过 MCP 生成图片、视频或发起代码重构
- 在自己 GPU 上训练角色 LoRA 并保持跨图像/视频一致性
- 离线环境下的本地 TTS、语音克隆与语音对话

## 场景标签

`RAG` `文档问答` `图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: **The self-hosted AI studio.** Chat with your own files, hand tasks to agents that use a real desktop and browser, r
> L26: - **It runs on your machine.** Language models, retrieval, agents and every generator run on your own hardware, thr
> L45: Guaardvark serves more than 50 tools over MCP and ships 17 agent skills, so the agent you already code with can ask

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `71b95c64aba3` · [字段定义](../../DATASET.md)*
