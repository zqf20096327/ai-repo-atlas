# Generated-Computers/GCPU

⭐ 374 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/Generated-Computers/GCPU) · [官网](https://generatedcomputers.com) · 组织维护

**让 AI agent 的代码与沙箱全在 GPU 内运行的系统**

GCPU 将调度器、agent 记忆、文件系统、shell 和工具整体搬进 GPU：CPU 完成启动后即被停止，每个 agent 回合在一个常驻 CUDA graph 内循环执行（调度、推理、执行工具、恢复）。提供 GPU 内存中的 copy-on-write 工作区（fork 约 15 µs）、加密模式（明文仅存在于 GPU 显存）与策略校验的工具调用。可通过 MCP 接入 Claude Code/Cursor，提供 Python SDK 与 OpenAI 兼容 API 服务 Hugging Face 模型。要求 Linux x86-64、NVIDIA GPU、CUDA 12.8 工具链与 g++，构建默认针对 sm_80。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CPU 启动后停止，agent 回合在单个 CUDA graph 内循环完成
- GPU 内存中的文件系统与沙箱，支持微秒级 fork 与 128 分支并行验证
- 加密模式：prompts/文件/代码仅在 GPU 显存解密，host 只持密文
- 以 MCP 服务器形式接入 Claude Code/Cursor/Antigravity，另提供 Python SDK

## 适用场景

- 给现有 coding agent 换上 GPU 沙箱并支持回滚与分支验证
- 多租户场景下在单卡 GPU 上跑带配额与密钥的 agent 服务
- 处理受监管数据时让 agent 在加密 enclave 中工作
- 本地运行 Hugging Face 模型并获得 OpenAI 兼容 API

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L41: GCPU rebuilds the computer inside the GPU. The scheduler, the agent's memory, its files, its shell and its tools al
> L50: Clients send requests to the GPU. Inside the GPU, one CUDA graph runs every agent turn as a loop: schedule, think, 
> L140: GCPU works without its own model. Put it behind Claude, GPT or vLLM, and your agent's tools run on the GPU.

## 星数曲线

```mermaid
xychart-beta
    title "Generated-Computers/GCPU 星数(近 18 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 0 --> 409
    line [17, 25, 86, 188, 207, 212, 297, 331, 343, 350, 353, 356, 363, 366, 367, 368, 370, 374]
```

2026-12-12 17 → 2026-12-30 374（+357）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `c2bf09cc1312` · [字段定义](../../DATASET.md)*
