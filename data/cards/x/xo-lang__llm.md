# xo-lang/llm

⭐ 3 · Metal · MIT · 推送 2026-12-20 · [GitHub](https://github.com/xo-lang/llm) · [官网](https://xolang.dev/docs/llm/) · 组织维护

**纯 Xo 语言的端到端 LLM 推理与训练栈，零 Python 依赖**

以 Xo 语言实现的三层 LLM 栈：engine/ 提供 macOS Metal 与 Windows/Linux Vulkan 两套推理引擎，支持 MLX safetensors 与 GGUF/量化权重加载、连续批处理解码、LoRA 热加载，并内置 OpenAI 与 Anthropic 兼容的 HTTP 服务；train/ 提供评测跑分、GRPO rollout 采集与 SWE 挖掘工具；bench/ 与 docs/ 存放基准结果与训练手册。要求 Apple Silicon Mac 或 Vulkan 1.1+ GPU，需 Xo 与 clang 从源码构建。附带原生 LoRA/GRPO 训练与 GPU 融合工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Xo 实现推理+训练+融合，仓库内无 Python 文件
- 本地服务器原生实现 OpenAI /v1/chat/completions 与 Anthropic /v1/messages 接口
- 支持 GGUF（Q4_0–Q8_0）与 4-bit/8-bit/MXFP4 safetensors 加载
- 内置 LoRA/GRPO/SAPO 训练与 GPU LoRA 融合命令

## 适用场景

- 本地起一个 OpenAI/Anthropic 兼容服务器供编码 Agent 使用
- 在 Apple Silicon 上运行并微调（LoRA）支持的模型家族
- 在无 Vulkan SDK 的 Windows/Linux GPU 环境做量化推理

## 场景标签

`推理引擎` `微调` `强化学习` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: The end-to-end pure-Xo LLM stack (**zero Python — `0` `.py` files, no ML framework, no venvs**). This repository cov
> L8:  - **macOS (Apple Silicon) via Metal (`engine/metal/`):** Metal Shading Language kernels built in Xo and compiled on
> L116: Both `metal serve` and `vulkan serve` expose the same HTTP server (`engine/chat/`):

## 星数曲线

```mermaid
xychart-beta
    title "xo-lang/llm 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `17c35b470f47` · [字段定义](../../DATASET.md)*
