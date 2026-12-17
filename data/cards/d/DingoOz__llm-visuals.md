# DingoOz/llm-visuals

⭐ 248 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/DingoOz/llm-visuals) · 个人维护

**本地 LLM 推理服务器的实时终端监控仪表盘**

用 Rust 编写的 TUI 仪表盘，自动探测本机已在运行的推理服务器（llama.cpp、ollama、vLLM、SGLang 等），读取服务器计数器与 NVIDIA/AMD/Intel GPU 遥测，实时展示 tok/s、TTFT、GPU 负载与显存、上下文占用、投机解码接受率、各层所在 GPU；经小补丁还可显示 MoE 专家路由。支持 demo 模式（无需服务器）、SQLite 日志与设置持久化。提供三个平台的预编译二进制，也可从源码构建。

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

- 自动探测本机推理服务器：扫描 /proc、解析命令行与 GGUF 头
- 实时展示 tok/s、TTFT、GPU 负载/显存、上下文填充与 MTP 接受率
- 支持 NVIDIA、AMD、Intel 及 Apple silicon 的 GPU 面板
- 提供 demo 模式与 Linux/macOS/Windows 六个预编译目标

## 适用场景

- 本地跑 llama-server 或 Ollama 时观察推理吞吐与延迟
- 排查多 GPU 下各层与显存的分布情况
- 观察 MoE 模型每个 token 的专家路由

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **A live terminal dashboard for the LLM running on your machine.**
> L5: It finds the inference servers you already have up (llama.cpp `llama-server`,
> L51: The dashboard auto-detects the server: it lists GPU compute processes, scans

## 星数曲线

```mermaid
xychart-beta
    title "DingoOz/llm-visuals 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 155 --> 256
    line [163, 177, 178, 191, 200, 206, 210, 216, 219, 222, 221, 222, 223, 225, 227, 228, 232, 233, 232, 236, 237, 244, 247, 248, 247, 248]
```

2026-11-18 163 → 2026-12-17 248（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `1dc6c18d8a70` · [字段定义](../../DATASET.md)*
