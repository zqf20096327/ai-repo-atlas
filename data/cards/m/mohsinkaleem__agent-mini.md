# mohsinkaleem/agent-mini

⭐ 30 · Python · MIT · 推送 2026-11-20 · [GitHub](https://github.com/mohsinkaleem/agent-mini) · [官网](https://mohsinkaleem.github.io/agent-mini/) · 个人维护

**本地小模型驱动的极简 CLI AI agent：执行 shell、文件、网页与记忆**

约 3,100 行 Python 的命令行 AI agent，仅依赖 httpx、click、rich。内置 shell 执行、文件读写与编辑、glob 搜索、DuckDuckGo 网页检索与抓取、跨会话记忆等工具，支持以 .py 插件扩展自定义工具。默认通过 Ollama 使用本地模型，也可接任何 OpenAI 兼容 API。安全机制包括工作区沙箱三级设置、命令/编辑前的确认列表、危险命令拦截与 /undo 回滚；README 注明这些守卫并非安全边界。附任务评测 harness、教学文档与开发流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认接入 Ollama 本地模型，兼容 OpenAI/LM Studio/vLLM/llama.cpp
- 针对 4B/9B 小模型调优，内置评测 harness
- workspace/readonly/unrestricted 三级沙箱与命令确认、/undo 回滚
- 通过 ~/.agent-mini/plugins/ 目录以 Python 插件添加自定义工具

## 适用场景

- 在自己的机器上用本地小模型跑一个可读的 agent
- 让 agent 代为执行 shell 命令、编辑文件并检索网页
- 通过插件机制为 agent 增加自定义工具
- 按 docs/LEARN.md 学习 agent 的实现原理

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: A small AI agent you can read in an afternoon. It runs shell commands, edits files, searches the web and remembers t
> L13: - **Local-first:** uses Ollama by default. OpenAI, LM Studio, vLLM and llama.cpp work too.
> L61: |`shell`|Runs a command in the workspace|

## 星数曲线

```mermaid
xychart-beta
    title "mohsinkaleem/agent-mini 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-12-04", "2026-12-16", "2026-12-19"]
    y-axis "stars" 25 --> 31
    line [26, 27, 29, 30, 30]
```

2026-11-20 26 → 2026-12-19 30（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e0df1e0e0229` · [字段定义](../../DATASET.md)*
