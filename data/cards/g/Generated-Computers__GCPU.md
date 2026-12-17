# Generated-Computers/GCPU

⭐ 212 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/Generated-Computers/GCPU) · [官网](https://generatedcomputers.com) · 组织维护

**为 AI agent 提供完全驻留 GPU 的操作系统与推理运行时**

GCPU 将推理控制平面与 agent 执行环境放入单个常驻 CUDA graph：复用 vLLM 的模型数学与注意力内核，以约 56µs 的 GPU 调度器替代 Python 主机循环，boot 完成后可将 CPU 进程 SIGSTOP。内置连续批调度、paged KV 与混合前缀缓存、token-ID 工具解析、能力策略、每 agent VRAM 文件系统，以及 GPU 内 bash/git/sqlite3/python3。README 标注适用范围：高频轻量工具调用；重型 CPU 构建仍建议 CPU 主机。需要 CUDA 12.8 与 NVIDIA A100 级 GPU。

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

- 单常驻 CUDA graph 承载推理调度与 agent 执行环境，稳态零服务器 CPU
- 复用 vLLM 模型内核与 FP8/AWQ/BF16 量化，支持 MTP/EAGLE-3 投机解码
- VRAM 内 CoW 文件系统微秒级分支，支持 K 路并行搜索与提前取消
- GPU 内置 bash/git/sqlite3 与 nvptx64 原生 CPython 3.12，经 CUDA MPS 隔离

## 适用场景

- 在高频工具调用场景为 agent 提供零主机 CPU 的推理与执行环境
- 在同一 GPU 上微秒级 fork 工作区做测试时搜索与 RL 分支实验
- 通过 RoCE/InfiniBand RDMA 远程运行 GPU agent 任务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6:  An operating system for agents that lives on the GPU.
> L48: - **Zero-CPU serving as step times shrink:** GCPU reuses **vLLM's exact model math, quantization (FP8/AWQ/BF16), an
> L147: - **Agent supervisor & policy (`sandbox/csrc/agentd.cu`, `sbx_agent.h`, `sandbox/py/policy.py`):** `agentd` runs a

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `cfa9462c5d88` · [字段定义](../../DATASET.md)*
