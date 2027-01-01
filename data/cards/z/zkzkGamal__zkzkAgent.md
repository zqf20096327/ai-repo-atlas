# zkzkGamal/zkzkAgent

⭐ 16 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/zkzkGamal/zkzkAgent) · 个人维护

**Linux 本地 AI 代理系统管理器：25 个工具执行任务并带确认门**

面向 Linux（Ubuntu/Debian）的 AI 代理，通过 LangGraph/StateGraph 运行时编排意图分类、多步规划与 25 个系统工具（文件操作、进程管理、网络检查、部署脚本等）。模型后端可切换：本地 Ollama、Nosana 去中心化 GPU 网络（API key 接入）或 HYBRID 混合模式（路由/聊天走本地、规划/工具调用走远端），远端中断时保留已完成步骤并允许 retry/continue。删除文件、装包、运行 shell 等危险操作需显式 yes/no 确认。需 Python 3.10+ 与较新版本 Ollama。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 25 个系统工具覆盖文件、进程、网络与部署操作，危险操作需确认门
- 三种模型后端：本地 Ollama / Nosana GPU / HYBRID 混合，.env 单变量切换
- Nosana 中断处理：保留已完成步骤，支持 retry/continue 与失败冷却
- 可选 Whisper 语音输入与 Coqui TTS / Kokoro 语音输出

## 适用场景

- 在 Linux 上用自然语言让代理执行文件与系统管理任务
- 小内存笔记本通过 Nosana 远端 GPU 驱动 27B 模型跑多步规划
- 需要危险命令逐项人工确认的自动化场景

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13: **zkzkAgent is an AI agent for Linux that runs tasks with 25 tools. It asks before it deletes files, installs or re
> L64: - **Nosana Backend**: Set `MODEL_TYPE=NOSANA` to run the agent's LLM on Nosana's decentralized GPU network — bigger
> L83: - **Confirmation Gates**: Destructive operations require explicit `yes/no` before execution; after `yes` the task c

## 星数曲线

```mermaid
xychart-beta
    title "zkzkGamal/zkzkAgent 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-31", "2027-01-01"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-02 15 → 2027-01-01 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `864af1b2770a` · [字段定义](../../DATASET.md)*
