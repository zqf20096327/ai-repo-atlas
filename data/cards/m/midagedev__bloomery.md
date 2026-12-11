# midagedev/bloomery

⭐ 82 · Rust · MIT · 推送 2026-12-09 · [GitHub](https://github.com/midagedev/bloomery) · 个人维护

**为超出显存/内存的 MoE 大模型提供 GPU+CPU 混合推理的服务器**

以 Rust 实现的 LLM 推理服务器（从 HTTP 服务到 CUDA kernel），面向大于 GPU 显存甚至主机内存的 mixture-of-experts 模型：将路由专家放在 GPU 与主机内存之间，运行时把高频专家移入显存，内存不足时从 NVMe 分页。提供 llama-server 兼容的 OpenAI 与 Anthropic HTTP API、GGUF/NVFP4/MLX 检查点加载、专家量化器 bloomery-quantize、跨请求存活的 prompt cache、投机解码与 CUDA graph。覆盖 Linux x86-64、DGX Spark/GB10、原生 Windows、WSL2 与 Apple Silicon（Metal 后端），并附桌面应用。预编译发布，无需 CUDA toolkit 或 Rust 工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 混合 GPU+CPU+NVMe 分层放置 MoE 专家权重，支持超过主机内存的模型（示例达 336.04 GB）
- llama-server 兼容：相同的 HTTP API（OpenAI/Anthropic）、GGUF 与放置类 flag（-dev/-ts/-ngl/--cpu-moe/-ot/--fit）
- bloomery-quantize 将 GGUF 路由专家栈写为 IQ1_S/IQ2_XSS，元数据与 llama-quantize 字节一致
- 面向 agent 的接口：--recommend/--dry-run/--json 输出 JSON 事件与命名退出码

## 适用场景

- 在单张或双张消费级/数据中心 GPU 上服务超过显存的 MoE 大模型
- 以 llama-server 兼容 API 替换现有 llama.cpp 服务端点而不改客户端
- 让 Claude Code/Codex 等编码 agent 通过 JSON 接口按机器能力自动选型并启动模型
- 在 DGX Spark 或 Apple Silicon Mac 上本地运行 Qwen 系列 MoE 模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3:  bloomery is a fast LLM inference server for mixture-of-experts models that are larger than the GPU.
> L5:  A drop-in llama-server, in Rust from the HTTP server down to the CUDA kernels.
> L59: - **llama-server compatible.** The same HTTP API (OpenAI and Anthropic), GGUF files and flag spellings, including t

## 星数曲线

```mermaid
xychart-beta
    title "midagedev/bloomery 星数(近 12 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 67 --> 84
    line [68, 73, 76, 77, 78, 77, 78, 80, 82, 83, 82, 82]
```

2026-11-12 68 → 2026-12-11 82（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `87f197f85d3d` · [字段定义](../../DATASET.md)*
