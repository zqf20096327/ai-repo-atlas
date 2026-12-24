# AriesOxO/piz

⭐ 45 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/AriesOxO/piz) · [官网](https://ariesoxo.github.io/projects/piz/) · 个人维护 · 中文 README

**终端自然语言生成 Shell 命令的 CLI 助手，多 LLM 后端**

用 Rust 编写的终端命令助手：用户用自然语言描述需求，工具调用 LLM 后端生成适配当前系统与 Shell 的命令，并提供执行/取消/编辑/重新生成的交互确认流程。关键机制包括三层安全防护（Prompt 层拒绝、本地正则注入检测、危险命令分级强制二次确认）、SQLite+TTL+LRU 的本地缓存、命令解释/纠错（最多 3 轮自动重试）、多候选方案与 Shell 集成（bash/zsh/fish/PowerShell）。提供 Homebrew、一键脚本、Cargo、二进制包多种安装方式。使用需配置至少一个 LLM 后端的 API key（Ollama 除外）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言生成适配当前系统与 Shell 的命令，带执行前确认流程
- 三层安全防护：Prompt 拒绝、本地注入检测正则、危险命令强制二次确认
- 4 个原生后端 + 12 个 OpenAI 兼容供应商预设
- SQLite 缓存（TTL/LRU/模型隔离）与 Shell 集成、补全、历史记录

## 适用场景

- 记不住具体命令时用中文描述需求直接生成命令
- 命令执行失败后用 piz fix 自动诊断修复
- 在脚本中用 --pipe 管道模式集成命令生成
- 本地通过 Ollama 后端离线生成命令

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L17: **piz** 解决一个问题：你知道想做什么，但记不住具体命令。用自然语言描述你的需求，piz 自动翻译成适合当前系统和 Shell 的命令。
> L28: - **多 LLM 后端** — 支持 OpenAI、Claude、Gemini、Ollama + 12 个 OpenAI 兼容供应商（DeepSeek、硅基流动、OpenRouter、Moonshot、智谱GLM、百度千帆、阿里

## 星数曲线

```mermaid
xychart-beta
    title "AriesOxO/piz 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 44 --> 46
    line [45, 45]
```

2026-11-25 45 → 2026-12-24 45（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `cb3b3342722b` · [字段定义](../../DATASET.md)*
