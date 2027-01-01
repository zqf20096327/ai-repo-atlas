# vllm-project/vllm-metal

⭐ 2,137 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/vllm-project/vllm-metal) · [官网](https://docs.vllm.ai/projects/vllm-metal) · 组织维护

**让 vLLM 在 Apple Silicon GPU 上运行的硬件插件**

vLLM 的社区维护硬件插件，使 vLLM 能在 Apple Silicon Mac 上以 MLX 作为主计算后端运行，并统一 MLX 与 PyTorch 到单一 lowering 路径。架构上由上游 vLLM 提供 API server、调度器与分页块管理器，mlx_lm 提供逐 token 模型层，本插件负责请求感知的注意力路径（分页 varlen kernel、M5 NAX prefill、投机解码）。要求 macOS 15 及以上；稳定版经 Homebrew 安装，开发版提供 curl 安装脚本，贡献代码需源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 MLX 为主计算后端，统一 MLX 与 PyTorch 到单一 lowering 路径
- 自研分页 varlen Metal kernel 作为默认注意力后端，含 M5 NAX prefill 与投机解码
- 通过 vLLM-Omni 支持文本生成图像（SDXL）与全双工语音对话
- 睡眠模式可在空闲时将显存归还其他应用

## 适用场景

- 在 Apple Silicon Mac 上本地部署 vLLM 服务模型
- 在没有 NVIDIA GPU 的机器上运行 OpenAI 兼容推理服务
- 参与 vLLM Metal 内核与 Python 代码的贡献开发

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: vLLM Metal is a plugin that enables vLLM to run on Apple Silicon Macs using MLX as the primary compute backend. It u
> L28: Upstream vLLM supplies the API server, scheduler, and paged block manager; mlx_lm supplies the token-wise model lay

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vllm-metal 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2026 --> 2147
    line [2036, 2046, 2049, 2057, 2060, 2072, 2076, 2078, 2081, 2083, 2089, 2091, 2097, 2098, 2100, 2104, 2107, 2110, 2119, 2121, 2123, 2126, 2130, 2134, 2137]
```

2026-12-03 2,036 → 2027-01-01 2,137（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f0cc892ca2ab` · [字段定义](../../DATASET.md)*
