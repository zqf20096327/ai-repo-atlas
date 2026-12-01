# midagedev/bloomery

⭐ 80 · Rust · MIT · 推送 2026-11-29 · [GitHub](https://github.com/midagedev/bloomery) · 个人维护

**为本地运行超显存 MoE 大模型的 GPU+CPU 混合推理服务器**

以 Rust 编写（含 CUDA/Metal kernel）的 LLM 推理服务器，面向参数量超出 GPU 显存的 mixture-of-experts 模型：路由专家驻留 GPU 与主机内存，运行中将高频专家换入显卡，内存不足时可从 NVMe 分页。提供与 llama-server 相同的 HTTP API（OpenAI 与 Anthropic 格式）、GGUF 加载与旗标拼写，客户端无需改动。安装脚本覆盖 Linux x86-64、WSL2、DGX Spark（GB10）与 Apple Silicon（Metal 后端），另提供 Homebrew、Docker 与 tarball；预编译发布无需 CUDA toolkit 或 Rust 工具链。附带量化工具与供 agent/脚本调用的启动接口文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GPU+CPU 混合专家放置与运行时调换，内存不足可从 NVMe 分页
- llama-server 兼容的 HTTP API（OpenAI/Anthropic）与 GGUF、放置旗标
- bloomery-quantize 按 K-quant 规则写出 IQ1_S/IQ2_XXS 路由专家量化
- 预编译发布覆盖 Linux x86-64、GB10、RTX 50 系（sm120a）与 Apple Silicon Metal

## 适用场景

- 在 24 GB 或更小显存的卡上运行 Qwen3-30B 级 MoE 模型，溢出部分放 CPU
- 以 llama-server 兼容 API 替换现有本地推理端点而不改客户端
- 在 DGX Spark 或 Apple Silicon Mac 上本地服务大参数 MoE 模型
- 让 Claude Code/Codex 等编码 agent 按机器配置自动选定并启动模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3:  bloomery is a fast LLM inference server for mixture-of-experts models that are larger than the GPU.
> L55: - **llama-server compatible.** The same HTTP API (OpenAI and Anthropic), GGUF files and flag spellings, including t
> L69: Every path below installs a prebuilt release: no CUDA toolkit and no Rust toolchain. The installer, the Docker imag

## 星数曲线

```mermaid
xychart-beta
    title "midagedev/bloomery 星数(近 16 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-01"]
    y-axis "stars" 51 --> 82
    line [54, 53, 54, 53, 61, 63, 64, 68, 73, 76, 77, 78, 77, 78, 80, 80]
```

2026-10-29 54 → 2026-12-01 80（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3d27529cb3ce` · [字段定义](../../DATASET.md)*
