# Mattbusel/Every-Other-Token

⭐ 33 · Rust · MIT · 推送 2026-11-15 · [GitHub](https://github.com/Mattbusel/Every-Other-Token) · [官网](https://mattbusel.github.io/Every-Other-Token/) · 个人维护 · 中文 README

**CLI 工具：实时查看 LLM 对每个 token 的置信度**

Rust 编写的命令行工具与单一二进制，流式输出时逐 token 显示模型置信度，并按“隔词重写”方式变换每隔一个 token，用于观察模型对输出的把握程度。支持 OpenAI、Anthropic、Gemini、Ollama 多种提供方，并可在无 API key 时以 mock 模式离线运行。通过 cargo 安装，也提供浏览器版与 Windows .exe，附 1,165 个测试与 docs.rs 文档。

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

- 流式展示每个 token 的置信度
- 隔词重写演示模型逐 token 的确定性
- 支持 OpenAI/Anthropic/Gemini/Ollama 四类提供方
- mock 模式无需 API key 即可离线运行

## 适用场景

- 检查提示词在不同位置上的模型置信度变化
- 以离线 mock 模式快速演示 logprobs 概念
- 对比同一提示在各提供方下的逐 token 置信度

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L11: - Shows each token's confidence live
> L13: - Runs OpenAI, Anthropic, Gemini, Ollama

## 星数曲线

```mermaid
xychart-beta
    title "Mattbusel/Every-Other-Token 星数(近 6 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-12-12", "2026-12-15"]
    y-axis "stars" 26 --> 34
    line [27, 29, 31, 32, 33, 33]
```

2026-11-16 27 → 2026-12-15 33（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `4af7f0b6f909` · [字段定义](../../DATASET.md)*
