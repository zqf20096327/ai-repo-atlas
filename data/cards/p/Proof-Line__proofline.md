# Proof-Line/proofline

⭐ 52 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Proof-Line/proofline) · 组织维护

**给 LLM/PyTorch 开发者的零 GPU 性能分析与内核编译规划工具**

Proofline 是面向 PyTorch 与 LLM 工作负载的 MLSys 分析工具：在 CPU 上对模型或内核做静态分析（roofline 估算、VRAM 占用、集群规模测算），无需加载权重即可解析 HF config.json/.safetensors/.gguf/.onnx 并输出 vLLM/SGLang 启动命令；可生成 PyTorch 补丁、Triton/CUDA autograd 内核与跨厂商微内核规划，并带 Z3 反例检查与配对基准测试。通过 CLI（26 个子命令）、MCP server（21 个工具）与 32 个技能手册供 Agent 调用；安装需 Python 3.10+ 与 C++23 编译器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零权重解析模型文件，输出 VRAM/成本/ETTR 与 vLLM/SGLang 启动命令
- 静态 Python AST → C++23 IR → 可编辑 .py 补丁与 git apply patch
- 内置 38 个硬件预设（NVIDIA/AMD/Apple/TPU/Ascend 等 8 家厂商），支持 15 秒实测校准
- 提供 MCP server（21 个 JSON-RPC 工具）与 32 个渐进式技能手册供 AI Agent 使用

## 适用场景

- 上 GPU 之前在 CPU 上估算 LLM 服务的 VRAM、成本与集群规模
- 静态分析并生成 PyTorch 优化补丁，替代 torch.compile 的部分场景
- 对现有 CUDA/HIP/Metal/Triton 内核做静态审计与竞态检查
- 让 Claude Code 等 Agent 通过 MCP 工具调用性能分析与调优流程

## 场景标签

 · 领域:机器学习系统/性能分析与编译

## 证据(README 行号)

> L7:  Zero-GPU Roofline, C++23 Compiler &amp; Micro-Kernel Planner for PyTorch, LLMs &amp; Coding Agents.
> L25: Most users never read a 500-line profiler manual — hand this prompt directly to **Claude Code, Codex, Cursor, or An
> L33: - **Native MCP server (`proofline mcp`)**: exposes **21 JSON-RPC tools** sharing the exact same C++23 engine and Du

## 星数曲线

```mermaid
xychart-beta
    title "Proof-Line/proofline 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 49 --> 53
    line [50, 52]
```

2026-12-31 50 → 2027-01-01 52（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `87b9b4096699` · [字段定义](../../DATASET.md)*
