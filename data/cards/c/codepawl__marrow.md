# codepawl/marrow

⭐ 93 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/codepawl/marrow) · 个人维护

**用 Blood 语言写的 ML 训练与推理运行时，支持 CPU/CUDA/Metal**

以自研 Blood 语言运行时实现的训练与推理框架：提供 autograd、神经网络、优化器、tokenizer、量化等核心包，核心包无 unsafe 块，CUDA/Metal/CBLAS FFI 放在可选包中。以免编译的预构建 bundle 分发（Windows/Linux x64、macOS Apple Silicon），runner、Hub、HTTP 服务器、MCP 服务器与 CPU benchmark 不依赖 Python；面向需要训练模型和本地推理 LLM 的开发者，附 PyTorch 迁移文档与面向 AI agent 的技能文件与 7 个 MCP 工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免编译预构建 bundle 安装，runner/HTTP/MCP 服务器无需 Python
- CPU、CUDA、Apple Metal 三后端，Windows/Linux bundle 含 CUDA 内核
- 面向 AI agent 的 SKILL.md 与七个 MCP 工具（info/doctor/models/fit/inspect/generate/quantize）
- MRW1 原生模型包格式，可从 GGUF 转换 Qwen3.5 与 MoE 模型

## 适用场景

- 在本地 CPU/GPU 上训练模型并保存、恢复 checkpoint
- 本地加载 Qwen3.5 等 GGUF 模型做文本生成与量化推理
- 让 AI coding agent 通过 MCP 工具直接调用训练与推理命令
- 从 PyTorch 迁移训练代码到自研运行时

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3:  Train and run models on CPU, CUDA and Apple Metal with a native runtime written in Blood.
> L25: The runner, Hub, HTTP server, MCP server and CPU benchmark run without Python. Windows and Linux bundles include CU
> L66: `marrow_mcp` exposes seven tools: `marrow_info`, `marrow_doctor`, `marrow_models`, `marrow_fit` (with `q4_0` KV est

## 星数曲线

```mermaid
xychart-beta
    title "codepawl/marrow 星数(近 6 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 21
    line [5, 16, 18, 19, 20, 20]
```

2026-12-27 5 → 2027-01-02 20（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a7c9235f7c32` · [字段定义](../../DATASET.md)*
