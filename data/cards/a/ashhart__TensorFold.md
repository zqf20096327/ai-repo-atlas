# ashhart/TensorFold

⭐ 2,930 · Zig · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/ashhart/TensorFold) · [官网](https://tensorfold.dev) · 个人维护

**在 Apple Silicon、NVIDIA 和 AMD GPU 上本地运行 LLM 的推理引擎**

TensorFold 用一个 Zig 二进制对外提供语言模型服务，读取多种预量化权重格式（GGUF、EXL3、MXFP4、FP8 等），直接执行 Metal、CUDA 或 HIP 内核，无需 Python 或 MLX。项目承诺 100% 位精确推理，禁止有损 KV 缓存、层跳过、运行时重量化等技术。提供终端聊天、OpenAI/Anthropic 兼容 API 与 MCP 工具，可一键为五个编码代理配置本地端点。Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Zig 二进制服务，无需 Python 或 MLX 安装
- 100% 位精确推理承诺，禁止各类有损运行时技术
- 支持 OpenAI 与 Anthropic 兼容 API 及 MCP 工具
- tensorfold setup 一键接入五个编码代理

## 适用场景

- 在 Apple Silicon 或 NVIDIA/AMD GPU 上本地运行语言模型
- 为 Claude Code、Cursor 等编码代理接入本地模型端点
- 通过 MCP 让代理检查硬件、拉取模型并启停本地服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: TensorFold serves language models from a Zig binary on Apple Silicon, NVIDIA and AMD GPUs.
> L9: The engine reads checkpoints, tokenizes requests and runs Metal, CUDA or HIP kernels directly.
> L100: - **OpenAI & Anthropic API:** serves `/v1/chat/completions`, `/v1/completions`, `/v1/responses`, `/v1/messages`, a

## 星数曲线

```mermaid
xychart-beta
    title "ashhart/TensorFold 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2562 --> 2958
    line [2595, 2606, 2620, 2637, 2646, 2686, 2705, 2721, 2733, 2748, 2756, 2764, 2777, 2782, 2794, 2816, 2828, 2836, 2848, 2857, 2870, 2877, 2885, 2908, 2917, 2925, 2925]
```

2026-12-04 2,595 → 2027-01-02 2,925（+330）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `aad2df4a4ae4` · [字段定义](../../DATASET.md)*
