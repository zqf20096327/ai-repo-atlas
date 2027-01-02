# Proof-Line/proofline

⭐ 52 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Proof-Line/proofline) · 组织维护 · 中文 README

**AI 系统虚拟实验室：在 CPU 上剖析与编译 PyTorch/LLM 工作负载**

面向 PyTorch 与 LLM 工作负载的剖析与编译工具链：在无 GPU 的 CPU 环境中完成模型/内核静态分析、LLM 与集群规模推算（0 权重加载）、跨厂商微内核规划，并输出可验证的 PyTorch 补丁、Triton/CUDA 内核代码。提供 26 个 CLI 子命令、21-22 个 MCP 工具与 33 个内嵌 Markdown 技能文件，供 AI Agent 通过 `proofline skill`/`proofline mcp` 调用；含 Z3 反例检查与配对基准校准。静态编译无需导入模型或 GPU，但生成代码需在真实硬件上运行验证。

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

- 零权重加载解析 HF config.json/.safetensors/.gguf/.onnx，输出 VRAM、$/1M tok 与 ETTR 及 vLLM/SGLang 启动命令
- 原生 MCP server 暴露 22 个 JSON-RPC 工具，33 个渐进式披露技能文件供 Agent 按需拉取
- 静态 Python AST → C++23 IR 编译，生成可编辑 .py 与 git apply 补丁
- 38 个内置硬件档案覆盖 NVIDIA/AMD/Apple/TPU/Ascend 等 8 个厂商，支持 15 秒实测校准

## 适用场景

- 在租用 GPU 前在 CPU 上推算 LLM 集群 VRAM 与部署命令
- 把 AI Agent 接入 MCP，让其剖析工作负载并产出经过验证的 PyTorch 补丁
- 对现有 CUDA/HIP/Metal/Triton 内核做静态审计与跨厂商规划
- 用配对基准与校准档案复现性能对比数据

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  Zero-GPU Roofline, C++23 Compiler &amp; Micro-Kernel Planner for PyTorch, LLMs &amp; Coding Agents.
> L33: - **Native MCP server (`proofline mcp`)**: exposes **22 JSON-RPC tools** sharing the exact same C++23 engine and Du
> L142: All 26 CLI subcommands (`proofline <verb>` or `python -m proofline <verb>`) and 21 MCP tools (`proofline mcp`) rou

## 星数曲线

```mermaid
xychart-beta
    title "Proof-Line/proofline 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 49 --> 53
    line [50, 52, 52]
```

2026-12-31 50 → 2027-01-02 52（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d8999c769659` · [字段定义](../../DATASET.md)*
