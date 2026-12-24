# peg/rampart

⭐ 94 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/peg/rampart) · [官网](https://rampart.sh) · 个人维护

**本地模型 AI 编码 agent 的操作守门工具，先检查再放行**

Rampart 面向运行在本地模型上的编码 agent：在 agent 执行读文件、跑命令、网络调用之前逐项检查，依据本机 YAML 规则给出 deny/ask/allow 三种裁决，不需要额外模型、不外发流量。launch 子命令安装钩子并验证拦截有效后，通过 Ollama 或 llama.cpp/LM Studio 的本地端点启动 Claude Code、Codex、opencode 等被包装的 agent，同时提供 rampart log 实时查看审计记录。README 明确声明它不是沙箱，只覆盖 hooks 可见的动作，建议与沙箱（OpenShell/Docker）配合使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 deny/ask/allow 三态裁决 agent 的每条动作
- 规则为本机 YAML 文件，无需模型参与、不外发流量
- rampart log --follow 实时查看决策日志
- 支持 Ollama、llama.cpp、LM Studio 本地后端与 --base-url 自定义端点

## 适用场景

- 让本地模型编码 agent 读写文件前拦截对 ~/.ssh 等敏感路径的访问
- 对 kubectl apply 等外部变更类命令设为人工确认
- 在保证不外发流量的前提下给 agent 加审计日志

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L12: A coding agent on a local model reads files, runs commands and calls the
> L14: checks each action the agent reports before it runs and answers **deny**, **ask** or **allow**,
> L40: agent on your model through Ollama. It works the same for `codex`,

## 星数曲线

```mermaid
xychart-beta
    title "peg/rampart 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-07", "2026-12-24"]
    y-axis "stars" 92 --> 95
    line [93, 94, 94]
```

2026-11-25 93 → 2026-12-24 94（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `576a9a1e703c` · [字段定义](../../DATASET.md)*
