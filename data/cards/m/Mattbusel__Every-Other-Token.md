# Mattbusel/Every-Other-Token

⭐ 33 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Mattbusel/Every-Other-Token) · [官网](https://mattbusel.github.io/Every-Other-Token/) · 个人维护 · 中文 README

**为提示词变更做 logprob 置信度回归测试的 CI 工具**

一个基于 OpenAI Chat Completions logprobs 的提示词回归测试工具：将两次 JSONL 捕获的响应按唯一 case 字符串配对，比较几何平均 token 概率的绝对下降，超过阈值即失败，无需第二次模型调用。提供 Rust CLI（Homebrew/Scoop 预编译包、cargo 安装）、GitHub Actions workflow、Rust 库与 Web UI；流式展示每个 token 的置信度，支持中途改写隔位 token 的扰动实验，接入 OpenAI、Anthropic、Gemini、Ollama 及免 key 的 mock 模式，另含 Python 包与 WebSocket API。README 提醒需搭配正确性测试使用，因为置信的答案可能出错。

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

- 配对 JSONL 响应做置信度回归检测，无需第二次模型调用
- 流式渲染每个 token 的置信度，支持中途改写隔位 token
- OpenAI/Anthropic/Gemini/Ollama 四家接入加免 key mock 模式
- 提供 GitHub Actions workflow、CLI 预编译包与 Web UI

## 适用场景

- CI 中检测提示词修改导致的 token 置信度下降
- 复用已保存的 Promptfoo 评估结果做配对置信度比较
- 在浏览器或 CLI 中实时观察 token 级置信度与扰动恢复

## 场景标签

`模型评测` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Compare token confidence across matched OpenAI Chat Completions in CI. Find prompt changes that lower confidence wit
> L76: - **Four providers, one binary.** OpenAI, Anthropic, Gemini and Ollama, plus a mock mode that runs anywhere with no

## 星数曲线

```mermaid
xychart-beta
    title "Mattbusel/Every-Other-Token 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-12", "2026-12-20"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-21 32 → 2026-12-20 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f254382848e8` · [字段定义](../../DATASET.md)*
