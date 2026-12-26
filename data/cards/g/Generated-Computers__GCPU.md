# Generated-Computers/GCPU

⭐ 367 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Generated-Computers/GCPU) · [官网](https://generatedcomputers.com) · 组织维护

**为 AI agent 提供全 GPU 内运行的代码沙盒与推理环境**

GCPU 将调度器、agent 记忆、文件系统、shell 与工具全部重建在 GPU 内存中，用单个持续运行的 CUDA graph 循环执行每个 agent 回合，CPU 完成启动后即停止。提供三类能力：低首 token 延迟的推理服务、GPU 内微秒级 fork 的代码沙盒（bash/git/python3/sqlite3），以及数据仅解密于 GPU 内的加密模式。可通过 MCP 接入 Claude Code、Cursor，或经 Python SDK/HTTP 使用；需要 Linux x86-64、NVIDIA GPU 与 CUDA 12.8 工具链。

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

- 单个 CUDA graph 驱动 agent 回合循环（调度/思考/行动/恢复），CPU 启动后休眠
- GPU 内存中的工作区支持 ~15µs 的写时复制 fork 与回滚
- 加密模式下提示词、文件与代码仅在 GPU 内解密，主机内存只存密文
- 通过 MCP 服务器接入 Claude Code/Cursor/Antigravity，或用 Python SDK 调用

## 适用场景

- 给 coding agent 提供 GPU 内沙盒，每步前存检查点、微秒级回滚
- 在同一 GPU 上并行测试数十个候选补丁，保留通过的那个
- 在受监管数据的场景中运行密封加密的私有 agent
- 多租户共享单 GPU 搭建带配额与计费的 agent 服务

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L41: GCPU rebuilds the computer inside the GPU. The scheduler, the agent's memory, its files, its shell and its tools al
> L140: GCPU works without its own model. Put it behind Claude, GPT or vLLM, and your agent's tools run on the GPU.
> L149: **Python SDK** (start the server first: `python3 sandbox/py/frontend/gcpu_sandbox_serve.py --gpu 0 --port 8820 --a

## 星数曲线

```mermaid
xychart-beta
    title "Generated-Computers/GCPU 星数(近 15 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 402
    line [17, 25, 86, 188, 207, 212, 297, 331, 343, 350, 353, 356, 363, 366, 367]
```

2026-12-12 17 → 2026-12-26 367（+350）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `6f177df34667` · [字段定义](../../DATASET.md)*
