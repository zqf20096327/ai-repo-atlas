# WeAreTheArtMakers/modAI-local

⭐ 33 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/WeAreTheArtMakers/modAI-local) · [官网](https://wearetheartmakers.github.io/modAI-local/) · 组织维护

**macOS 本地 AI 编码助手：自然语言生成并测试代码**

面向 Mac 用户的免费 AI 编码助手：用自然语言描述任务，本地模型写代码，MODAI 通过 Playwright 浏览器测试自动验证，失败时把原因反馈给模型重试。核心技术是 SSD 流式加载，可运行超过内存容量的 MoE GGUF 大模型（如 16 GB Mac 上跑 23.4 GB 模型），内存紧张时暂停模型。通过安装脚本或安装包部署，支持 LM Studio/Ollama 作为模型服务器，代码不出本机，云模型可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SSD 流式加载：在 16 GB Mac 上运行 23.4 GB 的 MoE GGUF 模型
- 浏览器测试驱动：任务以测试通过为准，不通过不移交
- 支持 LM Studio 与 Ollama 作为可选本地模型服务器
- 内存紧张时暂停模型，任务结束列出改动文件与网络使用

## 适用场景

- 在没有大内存的 Mac 上用本地大模型写网页和应用
- 离线环境下让 AI 生成并自动测试代码
- 希望代码不出本机的隐私敏感开发场景

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **A free AI coding assistant for your Mac.** Say what you want in plain words. MODAI writes and tests the code, even
> L21: With a local model, the AI runs on your Mac and your code stays there. Cloud models are optional.
> L96: |Running models|llama.cpp with our SSD streaming worker, Apple Metal|

## 星数曲线

```mermaid
xychart-beta
    title "WeAreTheArtMakers/modAI-local 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-12-24 33 → 2026-12-25 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a4cac06bc6c2` · [字段定义](../../DATASET.md)*
