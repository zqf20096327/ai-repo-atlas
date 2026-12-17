# Andgihat/strata-flint

⭐ 3 · C++ · MIT · 推送 2026-11-18 · [GitHub](https://github.com/Andgihat/strata-flint) · [官网](https://github.com/Andgihat/strata-flint/releases) · 个人维护

**面向本地用户的 Flint 40B MoE 模型 C++/CUDA 推理引擎**

针对 Flint 40B Preview（256 专家 MoE）的原生 C++/CUDA 推理引擎，编译目标覆盖 NVIDIA Turing/Ampere/Ada/Blackwell 架构与 CUDA 12.8。实现批量 Tensor Core GEMM prefill、CUDA Graph decode 回放、三级滑动窗口 KV cache（VRAM 热环 + 主机内存持久化，16GB GPU 上支持 256K 上下文）与动态 MoE 专家热交换。提供 `strata --serve` 行协议服务、OpenAI 兼容 API 与 Web Chat UI；另有桌面应用与终端安装脚本，支持多模型家族的下载与启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三级滑动 KV cache：VRAM 热环 + pinned 主机内存，16GB GPU 支持 256K 上下文
- CUDA Graph 回放 decode 与批量 Tensor Core prefill
- 动态 MoE 专家按路由使用情况经 PCIe 热交换，无需重编译计算图
- 提供 OpenAI 兼容 API、Web Chat UI、桌面应用与终端安装脚本

## 适用场景

- 在消费级 NVIDIA GPU 上本地运行 Flint 40B MoE 模型
- 长上下文（10K–256K）多轮对话推理
- 通过 OpenAI 兼容 API 将本地模型接入编码/Agent 工具

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4:  High-Performance Native C++/CUDA Inference Engine for Flint 40B Preview MoE
> L29: * **Server Protocol & Multi-Turn**: Native `strata --serve` line-protocol implementation (`READY`, `GEN`, `PP`, `T`
> L172: **Claude Code · Codex CLI · OpenCode · oh-my-pi · pi.dev · Hermes Agent · OpenClaw**, and more through the OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "Andgihat/strata-flint 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-17"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-17 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `c5c55253c59c` · [字段定义](../../DATASET.md)*
