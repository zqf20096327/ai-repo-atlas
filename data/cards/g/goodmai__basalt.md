# goodmai/basalt

⭐ 46 · Swift · MIT · 推送 2026-12-21 · [GitHub](https://github.com/goodmai/basalt) · [官网](https://bas-alt.vercel.app) · 组织维护

**把 Mac 变成本地 LLM 服务器的 Swift 推理服务端**

面向 Apple Silicon 的本地推理服务器：单一 Swift 6.4 二进制提供 OpenAI API、Anthropic API 与 MCP 接口，运行时无 Python、默认不走云端。功能覆盖开源模型推理服务、量化与 LoRA/PV-MACaQ 训练、声明式多模型 compose、模型权重 X-Ray 检查工具，并附带原生 macOS 应用。模型经 mlx-community/HF 加载，通过 Homebrew 分发，MIT 许可。另声明与同名 C++/CUDA 项目无关，后续将改名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制同时提供 OpenAI API、Anthropic API 与 MCP 接口
- 支持推理、量化与 LoRA/PV-MACaQ 训练
- 内置 Model X-Ray 权重检查工具与原生 macOS 应用
- Hugging Face 模型卡提供 Run with Basalt 一键启动

## 适用场景

- 在 Mac 上本地托管 OpenAI/Anthropic 兼容 API
- 让 Claude Code 直接连到本地模型使用
- 对开源权重模型做量化并打包发布

## 场景标签

`推理引擎` `模型量化` `微调` · 领域:训练与推理

## 证据(README 行号)

> L5: > Serve, train, quantize, compose and dissect open LLMs, VLMs, image/video/music DiTs, segmentation, neural TTS, ASR
> L52: **Five things in one repo:** a local inference server speaking OpenAI/Anthropic/MCP, universal any-to-any quantizat

## 星数曲线

```mermaid
xychart-beta
    title "goodmai/basalt 星数(近 13 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 8 --> 49
    line [11, 16, 17, 18, 20, 21, 25, 27, 31, 35, 36, 40, 46]
```

2026-12-06 11 → 2026-12-22 46（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7a8ef66b98b1` · [字段定义](../../DATASET.md)*
