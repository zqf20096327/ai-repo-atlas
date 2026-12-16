# DingoOz/llm-visuals

⭐ 247 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/DingoOz/llm-visuals) · 个人维护

**本地 LLM 推理服务的实时终端监控面板：展示 tok/s、TTFT、GPU 与专家路由**

Rust 编写的 TUI 仪表盘，自动发现本机已运行的推理服务器（llama.cpp、ollama、vLLM、SGLang 等），读取其计数器与 NVIDIA/AMD/Intel GPU 遥测，实时显示 tokens per second、首 token 时间、GPU 负载与显存、上下文占用、投机解码接受率、各 GPU 上的层分布；经小型服务器补丁后可显示 MoE 模型每个 token 的专家路由。通过 /proc 或进程列表解析命令行与 GGUF 头自动检测服务器，支持 Linux/macOS/Windows 三平台预编译二进制，带合成演示模式与日志数据库。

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

- 自动发现并接入本机多类推理服务器（llama.cpp/ollama/vLLM/SGLang 等）
- 读取 NVIDIA/AMD/Intel/Apple silicon GPU 遥测并渲染 truecolor 终端面板
- 显示 tok/s、TTFT、上下文占用、MTP 接受率与逐层 GPU 分布
- 配合服务器补丁可展示 MoE 专家路由

## 适用场景

- 本地跑 LLM 时实时观察吞吐、首 token 延迟与 GPU 占用
- 排查推理服务器进程与端口是否被正确识别
- 研究 MoE 模型的专家路由行为

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: It finds the inference servers you already have up (llama.cpp `llama-server`,
> L25: Requirements: a Rust toolchain (1.75+), `nvidia-smi` for NVIDIA GPU panels,
> L51: The dashboard auto-detects the server: it lists GPU compute processes, scans

## 星数曲线

```mermaid
xychart-beta
    title "DingoOz/llm-visuals 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 155 --> 256
    line [163, 177, 178, 191, 200, 206, 210, 216, 219, 222, 221, 222, 223, 225, 227, 228, 232, 233, 232, 236, 237, 244, 247, 248, 247]
```

2026-11-17 163 → 2026-12-16 247（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `0dc4bb2ce666` · [字段定义](../../DATASET.md)*
