# midagedev/bloomery

⭐ 91 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/midagedev/bloomery) · 个人维护

**单工作站运行 MoE 大模型的 GPU+CPU 混合推理服务器**

以 Rust 编写（含 CUDA 与 Metal 内核）的 MoE 模型混合 GPU+CPU 推理引擎，作为 llama-server 的替代服务器提供 OpenAI 与 Anthropic 兼容 API。模型专家自动分布到显存、内存与 NVMe，活跃专家自动置于 GPU，支持超过显存容量的模型。直接加载 GGUF、NVFP4/MXFP4 与 MLX 4-bit 检查点，无需转换。提供 install.sh、Homebrew、Docker 镜像与预编译包，无需 CUDA toolkit 或 Rust 工具链；支持 NVIDIA sm_86+ 与 Apple Silicon，AMD GPU 暂不支持。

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

- OpenAI 与 Anthropic API 兼容，可接入 Claude Code 等客户端
- 专家自动分布 GPU/内存/NVMe，可运行超过显存的模型
- GGUF、NVFP4、MXFP4、MLX 4-bit 检查点原样加载
- K/V 压缩缓存与跨轮 prompt cache，面向 coding agent 场景

## 适用场景

- 在工作站或 Mac 上本地运行大型 MoE 模型
- 给 Claude Code 或编程 agent 提供本地推理后端
- 无转换地服务已下载的 GGUF / NVFP4 / MLX 模型文件

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  Run frontier LLMs on one workstation or a Mac — fast on-GPU, and larger than your VRAM.
> L4:  Drop-in <code>llama-server</code> (OpenAI &amp; Anthropic API), written in pure Rust from HTTP to CUDA and Metal ke
> L46: - **Run models larger than your VRAM (and RAM).** Experts are spread over the GPU, system RAM and NVMe by themselve

## 星数曲线

```mermaid
xychart-beta
    title "midagedev/bloomery 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 81 --> 92
    line [82, 83, 82, 83, 85, 87, 88, 89, 90, 91, 91]
```

2026-12-04 82 → 2027-01-02 91（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c71d11cdd8d4` · [字段定义](../../DATASET.md)*
