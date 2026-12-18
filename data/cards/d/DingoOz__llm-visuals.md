# DingoOz/llm-visuals

⭐ 251 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/DingoOz/llm-visuals) · 个人维护

**终端仪表盘：实时监控本机运行的 LLM 推理服务器**

以 Rust 编写的 truecolor 终端 TUI 仪表盘，自动探测本机已运行的推理服务器（llama-server、ollama、vLLM、SGLang、TGI 等十余种），读取其计数器与 NVIDIA/AMD/Intel GPU 遥测，实时显示 tok/s、TTFT、GPU 负载与显存、上下文填充、投机解码接受率、各层在 GPU 上的分布，配合小型服务端补丁还可显示 MoE 模型的专家路由。支持 Linux/macOS/Windows，x86-64 与 ARM64，提供预编译二进制，含无需服务器的演示模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动探测本地推理服务器并解析 GGUF 头读取架构
- 显示 tok/s、TTFT、上下文填充与投机解码接受率
- 配合服务端补丁可查看 MoE 专家路由
- 支持 NVIDIA/AMD/Intel/Apple silicon GPU 遥测面板

## 适用场景

- 本地跑 llama.cpp/Ollama/vLLM 时实时观察吞吐与首 token 延迟
- 排查模型推理时的 GPU 负载与显存占用
- 观察 MoE 模型每个 token 的专家路由分布

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **A live terminal dashboard for the LLM running on your machine.**
> L5: It finds the inference servers you already have up (llama.cpp `llama-server`,
> L10: acceptance, which layers are busy on which GPU, and, with a small server patch,

## 星数曲线

```mermaid
xychart-beta
    title "DingoOz/llm-visuals 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 170 --> 256
    line [177, 178, 191, 200, 206, 210, 216, 219, 222, 221, 222, 223, 225, 227, 228, 232, 233, 232, 236, 237, 244, 247, 248, 247, 248, 249]
```

2026-11-19 177 → 2026-12-18 249（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `e34af828f205` · [字段定义](../../DATASET.md)*
