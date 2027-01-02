# Generated-Computers/GCPU

⭐ 378 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/Generated-Computers/GCPU) · [官网](https://generatedcomputers.com) · 个人维护

**为 AI agent 提供完全运行在 GPU 内的沙箱与推理运行时**

GCPU 将调度器、agent 记忆、文件系统、shell 和工具全部重建在 GPU 内存中，通过一个持续运行的 CUDA 图执行每个 agent 回合，CPU 仅负责启动后即停止。支持加密模式使明文只存在于 GPU 内存，每个 agent 拥有可写时拷贝 fork 的工作区（bash/git/python3/sqlite3），并可拉起 Hugging Face 模型提供 OpenAI 兼容 API。要求 Linux x86-64、NVIDIA GPU 与 CUDA 12.8 工具链，默认针对 sm_80 构建。提供 MCP 服务器与 Python SDK 供外部 agent 接入。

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

- 单一 CUDA 图内完成调度、推理与工具执行，启动后 CPU 使用为 0
- GPU 内存文件系统上 fork 约 15µs，支持每条命令前存 checkpoint 回滚
- 加密模式下提示词/文件/代码仅在 GPU 内存解密，宿主只持有密文
- ./gcpu 可下载并运行 Hugging Face 模型，提供 OpenAI 兼容 API 与 MCP/Python SDK 接入

## 适用场景

- 为编码 agent 提供 GPU 内沙箱，每条命令可回滚、只返回通过测试的 diff
- 在同一 GPU 上并发测试 32–128 个候选补丁并保留通过者
- 在受监管数据的隔离 enclave 中运行私有 agent
- 把已有 Claude Code/Cursor agent 的工具执行接入 GPU 沙箱

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L41: GCPU rebuilds the computer inside the GPU. The scheduler, the agent's memory, its files, its shell and its tools al
> L50: Clients send requests to the GPU. Inside the GPU, one CUDA graph runs every agent turn as a loop: schedule, think, 
> L140: GCPU works without its own model. Put it behind Claude, GPT or vLLM, and your agent's tools run on the GPU.

## 星数曲线

```mermaid
xychart-beta
    title "Generated-Computers/GCPU 星数(近 21 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 413
    line [17, 25, 86, 188, 207, 212, 297, 331, 343, 350, 353, 356, 363, 366, 367, 368, 370, 374, 376, 377, 377]
```

2026-12-12 17 → 2027-01-02 377（+360）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `5dc94fb0ff59` · [字段定义](../../DATASET.md)*
