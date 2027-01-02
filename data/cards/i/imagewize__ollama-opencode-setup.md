# imagewize/ollama-opencode-setup

⭐ 14 · Shell · MIT · 推送 2026-12-30 · [GitHub](https://github.com/imagewize/ollama-opencode-setup) · 个人维护

**在 Apple Silicon Mac 上本地运行 Open Code CLI 的 Ollama 配置与文档集**

为在 M 系列 Mac 上用本地 Ollama 模型驱动 Open Code CLI 提供配置文件、Modelfile、提示词示例与文档。包含 32k 上下文变体的构建方法、工具调用能力测试脚本与测试套件，并按硬件（M1 16GB、M4 24GB）列出实测的模型清单及工具调用支持情况。使用方式是拉取模型、通过 Modelfile 构建上下文变体，再将 opencode.json 链接或复制到项目中。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 opencode.json 配置与可复现的 Modelfile（如 32k 上下文变体）
- scripts/tool-call-test.sh 验证模型的工具调用能力
- 按 M1 16GB 与 M4 24GB 硬件列出实测模型清单与工具调用支持标记
- 附带代码审查、重构、多文件分析等提示词示例与全套文档

## 适用场景

- 在 M 系列 Mac 上离线运行 AI 编码助手
- 为本地模型构建更大上下文窗口的变体
- 筛选支持工具调用的本地模型

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Configuration and documentation for running Open Code CLI with local Ollama models on Apple Silicon (M-series) Macs.
> L7: 1. **Install prerequisites:** Ollama and Open Code CLI

## 星数曲线

```mermaid
xychart-beta
    title "imagewize/ollama-opencode-setup 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-04 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7c753577dfc7` · [字段定义](../../DATASET.md)*
