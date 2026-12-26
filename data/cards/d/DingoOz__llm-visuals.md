# DingoOz/llm-visuals

⭐ 252 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/DingoOz/llm-visuals) · 个人维护

**本地 LLM 终端实时仪表盘：展示 tok/s、TTFT、GPU 与 MoE 路由**

Rust 编写的 TUI 仪表盘，自动探测本机已运行的推理服务器（llama.cpp、ollama、vLLM、SGLang 等），读取其计数器与 NVIDIA/AMD/Intel GPU 遥测，展示 tok/s、TTFT、GPU 负载与显存、上下文填充、投机解码接受率、各层所在 GPU；加服务器补丁后可显示 MoE 专家路由。需 Rust 工具链编译，或使用 release 预编译二进制；支持 Linux/macOS/Windows，另有无服务器依赖的演示模式。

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

- 自动探测推理服务器：扫描进程、解析命令行与 GGUF 头获取模型路径、端口、上下文
- 展示 tok/s、TTFT、GPU 负载/显存、上下文填充、投机解码接受率、层级分布
- 补丁后可显示 MoE 模型逐 token 专家路由
- 提供 --demo 合成模式，无服务器也能运行

## 适用场景

- 本地运行 llama-server 时监控推理吞吐与首 token 延迟
- 观察 GPU 利用率、显存与 PCIe 流量随请求变化
- 查看 MoE 模型每 token 的专家路由分布
- 多 GPU 机器上查看各层分布情况

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **A live terminal dashboard for the LLM running on your machine.**
> L26: Requirements: a Rust toolchain (1.75+), `nvidia-smi` for NVIDIA GPU panels,
> L52: The dashboard auto-detects the server: it lists GPU compute processes, scans

## 星数曲线

```mermaid
xychart-beta
    title "DingoOz/llm-visuals 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-26"]
    y-axis "stars" 216 --> 255
    line [219, 222, 221, 222, 223, 225, 227, 228, 232, 233, 232, 236, 237, 244, 247, 248, 247, 248, 249, 251, 252, 252]
```

2026-11-27 219 → 2026-12-26 252（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `ce334b1344ce` · [字段定义](../../DATASET.md)*
