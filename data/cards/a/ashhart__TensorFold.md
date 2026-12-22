# ashhart/TensorFold

⭐ 2,828 · Zig · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/ashhart/TensorFold) · [官网](https://tensorfold.dev) · 个人维护

**本地 LLM 推理服务：为编程 Agent 提供本地模型端点**

以 Zig 二进制运行的本地语言模型推理服务器，支持 Apple Silicon（Metal）、NVIDIA（CUDA）与 AMD（ROCm/HIP）GPU，读取模型检查点并对请求分词、直接执行后端内核，无需 Python 或 MLX。提供 OpenAI 与 Anthropic 兼容 API、终端聊天、MCP 工具，并可一键为五种编程 Agent 写入本地端点配置。模型权重遵循各自许可；Linux NVIDIA 需 glibc 2.28+ 与 NVIDIA 驱动 R580+。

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

- Zig 单一二进制服务，无需 Python 或 MLX 安装
- Metal、CUDA、HIP 三种后端内核直接运行
- 提供 OpenAI/Anthropic 兼容 API 端点与 MCP 工具
- tensorfold setup 一键接入五种编程 Agent 并保留原配置

## 适用场景

- 为 Claude Code/Codex 等 Agent 接入本地模型服务
- 在 Apple Silicon 或 GPU 服务器上本地部署开源模型
- 通过 MCP 让 Agent 检查硬件、拉取并启停本地模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: TensorFold serves language models from a Zig binary on Apple Silicon, NVIDIA and AMD GPUs.
> L77: - **OpenAI & Anthropic API:** serves `/v1/chat/completions`, `/v1/completions`, `/v1/responses`, `/v1/messages`, an

## 星数曲线

```mermaid
xychart-beta
    title "ashhart/TensorFold 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 2331 --> 2873
    line [2376, 2388, 2431, 2480, 2507, 2522, 2533, 2553, 2578, 2595, 2606, 2620, 2637, 2646, 2686, 2705, 2721, 2733, 2748, 2756, 2764, 2777, 2782, 2794, 2816, 2828]
```

2026-11-23 2,376 → 2026-12-22 2,828（+452）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `dab09ed273e6` · [字段定义](../../DATASET.md)*
