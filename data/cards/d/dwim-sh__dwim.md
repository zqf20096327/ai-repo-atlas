# dwim-sh/dwim

⭐ 55 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/dwim-sh/dwim) · [官网](https://dwim.sh) · 个人维护

**本地优先、可上云的编码 agent CLI，一体化自带模型与引擎**

单个 Rust 程序内集成 agent、模型与运行引擎：默认在本机运行 Inkling-2-Mini（26B/3.4B 激活），无 API key、数据不出机器，支持 Metal/CUDA/Vulkan 后端；可将会话切换到 OpenRouter、Vercel AI Gateway 等托管，或接入自建 llama.cpp/vLLM 服务器运行 Inkling 2 或 Qwen3.8。不先询问即执行 shell 命令，README 建议在沙箱中运行。模型 17.6 GB，需 32 GiB 内存，首次使用时下载到 Hugging Face 缓存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent、模型与引擎合一的 Rust 单程序，本地默认无 API key
- 会话可在本机、云端托管与自建 llama.cpp/vLLM 服务器间迁移且不丢上下文
- 支持 Metal、CUDA、Vulkan 三种本地推理后端
- 通过 skills 供 Claude Code 或 Codex 作为子 agent 调用

## 适用场景

- 在终端里对项目目录下指令，让模型读文件、改代码、跑命令
- 无网络或不愿上传代码时本地完成编码任务
- 主 agent 负责规划与审查，把代码编写委托给本地 GPU 上的 dwim

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **A coding agent that you control.**
> L9: The agent, the model, and the engine that runs it, in one Rust program.
> L10: Local by default: no API key, no cloud, and nothing leaves your machine

## 星数曲线

```mermaid
xychart-beta
    title "dwim-sh/dwim 星数(近 13 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-29", "2026-12-02", "2026-12-06", "2026-12-07"]
    y-axis "stars" 31 --> 57
    line [33, 35, 36, 37, 38, 41, 44, 49, 52, 53, 54, 55, 55]
```

2026-11-08 33 → 2026-12-07 55（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `8f0923685b3b` · [字段定义](../../DATASET.md)*
