# kongtou20070406/proofline

⭐ 44 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/kongtou20070406/proofline) · 个人维护 · 中文 README

**面向 ML/LLM 工程师的零 GPU 性能剖析与编译规划工具**

在 CPU 上静态剖析 PyTorch 模型与 kernel：解析 HF config.json/.safetensors/.gguf/.onnx（0 权重加载）估算 VRAM、成本与集群 ETTR，并生成 vLLM/SGLang 启动命令；提供 Python AST→C++23 IR→patch 的源码编译、跨厂商 micro-kernel 计划、PTX/Z3 审计与配对基准。通过 CLI、Python SDK、MCP server（21 个工具）与 32 个技能文档供 AI Agent 调用。许可为 CC BY-NC 4.0，需 Python 3.10+ 与 C++23 编译器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 0 权重加载解析模型文件，输出 VRAM、$/1M tok 与 1k–10k GPU ETTR 估算
- 26 个 CLI 子命令、21 个 MCP JSON-RPC 工具与 32 个技能文档共用同一 C++23 引擎
- 静态 Python AST→C++23 IR→可编辑 .py 与 git apply patch
- 38 个跨 8 厂商的内置硬件预设，支持 15 秒校准提交

## 适用场景

- 上 GPU 前在 CPU 上估算 LLM 部署的显存与成本
- 让 AI Agent 通过 MCP 工具剖析并优化 PyTorch 工作负载
- 对现有 CUDA/HIP/Metal/Triton kernel 做静态审计
- 对比不同 GPU/集群配置的推理吞吐与成本

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L7:  Zero-GPU Roofline, C++23 Compiler &amp; Micro-Kernel Planner for PyTorch, LLMs &amp; Coding Agents.
> L33: - **Native MCP server (`proofline mcp`)**: exposes **21 JSON-RPC tools** sharing the exact same C++23 engine and Du
> L126: All 26 CLI subcommands (`proofline <verb>` or `python -m proofline <verb>`) and 21 MCP tools (`proofline mcp`) rou


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6cf306a0b500` · [字段定义](../../DATASET.md)*
