# Generated-Computers/GCPU

⭐ 363 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Generated-Computers/GCPU) · [官网](https://generatedcomputers.com) · 组织维护

**把 AI agent 的运行时整个搬进 GPU 的系统**

GCPU 将调度器、agent 内存、文件系统、shell 与工具全部构建在 GPU 内，以一个持续运行的 CUDA graph 执行 agent 的 schedule-think-act-resume 循环；CPU 完成启动后即被停止。支持加密模式下数据仅在 GPU 内存解密、agent 工作区以 copy-on-write 方式微秒级 fork、K 路分支并行验证后保留通过者。可通过 MCP 接入 Claude Code/Cursor 等客户端，也可配 Python SDK 或内置 Chat API 独立运行模型与 agent。构建需 Linux x86-64、NVIDIA GPU、CUDA 12.8 与 g++。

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

- 单一 CUDA graph 循环执行 agent 的调度、思考、行动、恢复
- GPU 内存工作区 fork 约 15µs，支持每步检查点与 128 分支并行验证
- 加密模式下明文不出 GPU，红队测试 72/72 拦截
- 提供 MCP 服务器与 Python SDK 两种接入方式

## 适用场景

- 让 coding agent 每条命令前存检查点、失败即回滚
- 一次在单 GPU 上并行测试数十个候选补丁
- 在密封隔离环境中处理受监管数据
- 单机多租户共享 GPU 并做配额与计费管理

## 场景标签

`编码 Agent` `推理引擎` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L41: GCPU rebuilds the computer inside the GPU. The scheduler, the agent's memory, its files, its shell and its tools al
> L50: Clients send requests to the GPU. Inside the GPU, one CUDA graph runs every agent turn as a loop: schedule, think, 
> L140: GCPU works without its own model. Put it behind Claude, GPT or vLLM, and your agent's tools run on the GPU.

## 星数曲线

```mermaid
xychart-beta
    title "Generated-Computers/GCPU 星数(近 13 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 397
    line [17, 25, 86, 188, 207, 212, 297, 331, 343, 350, 353, 356, 363]
```

2026-12-12 17 → 2026-12-24 363（+346）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `73165af12d5c` · [字段定义](../../DATASET.md)*
