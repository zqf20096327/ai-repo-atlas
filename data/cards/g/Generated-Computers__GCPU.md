# Generated-Computers/GCPU

⭐ 212 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/Generated-Computers/GCPU) · [官网](https://generatedcomputers.com) · 组织维护

**AI agent 专用 GPU 内运行环境：调度/沙箱/记忆全在 GPU 上**

将调度器、agent 记忆、文件系统、shell 与工具全部重建于 GPU 内存中，通过一个持续运行的 CUDA 图执行 agent 的调度-思考-行动循环；CPU 完成启动后即停止。提供 GPU 沙箱（bash/git/python3/sqlite3、写时复制 fork）、加密模式（明文仅存在于 GPU 内存）与 MCP/Python SDK 接入方式，可配合 Claude Code、Cursor 等已有 agent 使用，也可内置模型独立运行。构建需要 Linux x86-64、NVIDIA GPU 与 CUDA 12.8 工具链，测试环境为 A100。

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

- 单 CUDA 图运行 agent 循环，启动后 CPU 占用为 0
- GPU 内存文件系统支持写时复制 fork（约 15 µs）与批量分支测试
- 加密模式下明文仅存在于 GPU 内存，并含策略校验与 token ID 读取工具调用
- 提供 MCP server 与 Python SDK 接入外部 agent（Claude Code/Cursor/Antigravity）

## 适用场景

- 给已有的 Claude Code 或 Cursor agent 提供 GPU 沙箱工具执行环境
- 在同一块 GPU 上为多个用户提供隔离的 agent 运行空间
- 处理敏感数据时让提示词与代码只解密于 GPU 内存
- 一次并行测试大量候选补丁并保留通过者

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L50: Clients send requests to the GPU. Inside the GPU, one CUDA graph runs every agent turn as a loop: schedule, think, 
> L125: |**A GPU sandbox for the agent you already use.** It plugs into Claude Code, Cursor or Antigravity in 60 seconds.|
> L140: GCPU works without its own model. Put it behind Claude, GPT or vLLM, and your agent's tools run on the GPU.

## 星数曲线

```mermaid
xychart-beta
    title "Generated-Computers/GCPU 星数(近 6 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 231
    line [17, 25, 86, 188, 207, 212]
```

2026-12-12 17 → 2026-12-17 212（+195）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `ecfcf04af739` · [字段定义](../../DATASET.md)*
