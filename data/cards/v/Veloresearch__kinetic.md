# Veloresearch/kinetic

⭐ 319 · Rust · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/Veloresearch/kinetic) · [官网](https://veloresearch.com/research/kinetic) · 组织维护

**在本机运行 AI 的开源推理引擎：读 GGUF，精确输出**

用 Rust 编写的本地大模型推理引擎，读取 GGUF 格式文件并在 CPU 与 NVIDIA/AMD/Intel/Apple GPU 上运行模型，单二进制分发，覆盖 Windows/Linux/macOS。核心机制包括 RAD-1 精确投机解码、Warm Start 提示缓存、Zero Wait 边输入边处理、Torque 内核图重放、Convoy 并发批处理等，全部保证输出与普通解码逐 token 一致。提供 kinetic pull/chat/serve 命令、浏览器控制台、OpenAI 风格 API，可复用 Ollama 与 LM Studio 已下载的模型。当前为 beta（0.1.x）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读取 GGUF 文件并在 CPU 与 NVIDIA/AMD/Intel/Apple GPU 上运行
- RAD-1 投机解码与 Warm Start 缓存等加速技术不改变输出 token
- 单二进制安装，仅依赖图形驱动而非 CUDA toolkit
- 识别本机已有的 Ollama、LM Studio、Hugging Face 缓存模型

## 适用场景

- 在个人电脑本地聊天或调用 API 运行 GGUF 模型
- 小显存 GPU 上运行较大模型（专家分层到内存/磁盘）
- 多请求并发推理服务（kinetic serve --parallel）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: ### The open engine for running AI on your own computer.
> L5: Written in Rust. It reads GGUF files, the format llama.cpp uses, and runs the models it
> L70: **0.2 is the release where Kinetic runs every popular model llama.cpp runs.** The map shows where we are.

## 星数曲线

```mermaid
xychart-beta
    title "Veloresearch/kinetic 星数(近 21 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 136 --> 335
    line [152, 246, 263, 270, 275, 276, 278, 280, 283, 284, 285, 286, 295, 303, 304, 305, 306, 310, 315, 319, 319]
```

2026-11-20 152 → 2026-12-19 319（+167）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c7063783ccfa` · [字段定义](../../DATASET.md)*
