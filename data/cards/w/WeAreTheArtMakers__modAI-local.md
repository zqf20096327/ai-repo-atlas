# WeAreTheArtMakers/modAI-local

⭐ 33 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/WeAreTheArtMakers/modAI-local) · [官网](https://wearetheartmakers.github.io/modAI-local/) · 组织维护 · 中文 README

**Mac 本地 AI 编码助手：本地模型写码并测试，支持超内存大模型**

面向 macOS 的开源本地 AI 编码助手，用户用自然语言描述任务，本地模型生成代码，MODAI 通过离线浏览器测试（Playwright）验证结果，失败时将原因回传给模型重试。核心机制是 SSD 流式加载：MoE GGUF 模型保留在 SSD 上按需读取，使 23 GB 模型可在 16 GB 内存的 Apple Silicon Mac 上运行，内存紧张时暂停模型让位给其他应用。通过 curl 脚本或安装包安装，MIT 许可。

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

- SSD 流式加载 MoE GGUF 模型，23 GB 模型可在 16 GB Mac 上运行
- 浏览器测试驱动：测试不通过则将原因反馈给模型重试
- 隔离 Git 副本与文件版本保障变更安全
- 可选 LM Studio / Ollama 作为模型服务器

## 适用场景

- 在内存有限的 Mac 上运行超过内存容量的本地大模型写代码
- 离线环境下用自然语言生成网页或应用
- 让本地模型生成代码后自动通过浏览器测试验证

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **A free AI coding assistant for your Mac.** Say what you want in plain words. MODAI writes and tests the code, even
> L87: - **Big models on an ordinary Mac.** The model stays on the SSD. MODAI reads only the parts it needs.
> L98: |Running models|llama.cpp with our SSD streaming worker, Apple Metal|

## 星数曲线

```mermaid
xychart-beta
    title "WeAreTheArtMakers/modAI-local 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-12-24 33 → 2026-12-26 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5a03de0f80a2` · [字段定义](../../DATASET.md)*
