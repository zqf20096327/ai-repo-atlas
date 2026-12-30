# ashhart/TensorFold

⭐ 2,908 · Zig · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/ashhart/TensorFold) · [官网](https://tensorfold.dev) · 个人维护

**面向开发者的本地 LLM 推理引擎，可接入编码 Agent**

用 Zig 编写的 LLM 推理服务引擎，在 Apple Silicon、NVIDIA 和 AMD GPU 上通过 Metal、CUDA 或 HIP 内核直接运行模型：读取 checkpoint、对请求分词并提供持久本地服务，无需 Python 或 MLX 环境。提供 OpenAI/Anthropic 兼容 API 端点、终端聊天、模型下载与差量更新，并能自动配置 Claude Code、Codex、Cursor、OpenCode、Continue 五种编码 Agent 的接入与 MCP。安装提供 Homebrew、签名校验安装脚本、Windows PowerShell 及源码构建途径；模型权重有独立许可。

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

- Zig 单二进制服务，无需 Python 或 MLX 安装
- 支持 Metal、CUDA、HIP 内核，覆盖 Apple Silicon/NVIDIA/AMD GPU
- 提供 OpenAI 与 Anthropic 兼容 API 及 MCP 工具
- 一条命令配置五种编码 Agent 的接入（--dry-run/--check/--uninstall）

## 适用场景

- 在本机为编码 Agent 提供本地模型推理端点
- 通过兼容 API 在本地运行并测试开源模型
- 用 MCP 让 Agent 管理本地模型与推理服务器

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: TensorFold serves language models from a Zig binary on Apple Silicon, NVIDIA and AMD GPUs.
> L79: - **OpenAI & Anthropic API:** serves `/v1/chat/completions`, `/v1/completions`, `/v1/responses`, `/v1/messages`, an

## 星数曲线

```mermaid
xychart-beta
    title "ashhart/TensorFold 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2496 --> 2945
    line [2533, 2553, 2578, 2595, 2606, 2620, 2637, 2646, 2686, 2705, 2721, 2733, 2748, 2756, 2764, 2777, 2782, 2794, 2816, 2828, 2836, 2848, 2857, 2870, 2877, 2885, 2908]
```

2026-12-01 2,533 → 2026-12-30 2,908（+375）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `9ad836044a07` · [字段定义](../../DATASET.md)*
