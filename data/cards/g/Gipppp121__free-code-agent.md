# Gipppp121/free-code-agent

⭐ 4 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/Gipppp121/free-code-agent) · 个人维护

**命令行工具：按硬件自动选本地编码模型并接入编码 agent**

单文件 Python CLI（fca），扫描 OS/CPU/RAM/GPU 信息后，从内置 8 个本地编码模型目录中匹配内存预算，为 Ollama 生成调整好上下文窗口（8K-128K）的 Modelfile 并创建 fca-coder 模型；随后打印可直接粘贴的配置，把 Claude Code、Codex、Aider 或 OpenCode 指向本地 Ollama 端点。附带 fca bench 测量首 token 延迟与生成速度、fca doctor 做环境自检。安装器无依赖、无 sudo；模型下载 2-20 GB，仅支持通过 Ollama 拉取模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令扫描 GPU/RAM 并从 8 模型目录自动选型与上下文调参（16K-128K）
- fca wire 打印 Claude Code / Codex / Aider / OpenCode 的即用配置
- fca bench 在本机测量 time-to-first-token 与 tokens/second
- 零依赖单文件安装，支持 --dry-run 预览全部命令

## 适用场景

- 在没有云订阅的情况下用本地模型驱动现有编码 agent
- 根据显卡或统一内存大小挑选能跑得动的编码模型与上下文
- 为局域网 GPU 机器配置远程 Ollama 后端

## 场景标签

 · 领域:开发者工具/本地模型配置

## 证据(README 行号)

> L4:  One command scans your GPU/RAM, picks the strongest coding model that fits, tunes a 16K to 128K context in Ollama, 
> L16: `fca` fixes the three boring parts in one pass: **pick** the right model for your memory, **tune** the context wind
> L113: Prints ready-to-paste config pointing your agent at the local model. `--shell powershell` for Windows, `--host` fo

## 星数曲线

```mermaid
xychart-beta
    title "Gipppp121/free-code-agent 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `899df2f79722` · [字段定义](../../DATASET.md)*
