# aivrar/vllm-windows-build

⭐ 70 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/aivrar/vllm-windows-build) · [官网](https://github.com/aivrar/vllm-windows-build/wiki) · 个人维护

**为 Windows 用户提供的 vLLM 原生预编译 CUDA 轮子**

将 vLLM 服务引擎移植到原生 Windows 的预编译 wheel 仓库，无需 WSL/Docker/Linux 虚拟机。包含 Multi-TurboQuant 在内的 10 种 KV cache 压缩方法、可选的 CPU/文件系统 prompt-KV 分层卸载、Rust 前端与工具解析器、RTX 20xx Turing 兼容启动参数，覆盖 SM 7.5-12.0 的 GPU 内核。提供历史版本 wheel 下载、源码补丁与 Windows 编译工作流；验证记录基于 RTX 3090，Blackwell FP8/NVFP4 存在已知限制。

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

- 原生 Windows vLLM wheel，无需 WSL 或 Docker
- 10 种 KV cache 压缩方法（Multi-TurboQuant + 上游 TurboQuant）
- CPU/文件系统/NVMe 分层 KV 卸载，支持跨进程缓存复用
- --turing-compat 兼容参数与 SM 7.5-12.0 多架构内核

## 适用场景

- 在 Windows 上直接部署 vLLM 服务 LLM 而不装 Linux 虚拟机
- 显存受限时用 KV 卸载扩展上下文长度
- 使用 RTX 20 系显卡运行带量化 KV cache 的模型服务

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L53: **Native Windows build of vLLM 0.34.0 - no WSL, no Docker, no Linux VM.**
> L66: vLLM is the most popular open-source LLM serving engine, but it
> L67: officially only supports Linux. This repo provides a **pre-built wheel**

## 星数曲线

```mermaid
xychart-beta
    title "aivrar/vllm-windows-build 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-28", "2026-12-02", "2026-12-05"]
    y-axis "stars" 62 --> 71
    line [64, 63, 65, 66, 67, 68, 69, 70, 70]
```

2026-11-02 64 → 2026-12-05 70（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `3fb9408ce909` · [字段定义](../../DATASET.md)*
