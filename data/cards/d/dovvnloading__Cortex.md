# dovvnloading/Cortex

⭐ 37 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/dovvnloading/Cortex) · [官网](https://dovvnloading.github.io/Cortex/) · 个人维护

**Windows 本地优先 AI 工作台：本地模型聊天与可控编码 Agent**

面向 Windows 10/11 的本地优先 AI 桌面应用：通过 Ollama 或自带管理的 llama.cpp 运行时加载 GGUF 模型进行本地聊天，对话存于 SQLite、记忆存于本地文件。代码解释器在受限 Python 中运行，需用户逐次批准；Agent 模式默认关闭，在项目副本上工作、每次编辑前询问并输出 diff 由用户接受。模型提供方可选云端。源码方式运行，需 Git、Python 3.11+、Node.js 22/24 与 WebView2。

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

- 支持 Ollama 服务的模型与自管理 llama.cpp 运行时加载 GGUF
- 受限 Python 代码解释器，逐次审批后才运行
- Agent 模式在项目副本上编辑，按 diff 逐项接受
- API 仅监听 loopback，提示与回复不写入诊断日志

## 适用场景

- 在自己电脑上与本地模型聊天处理日常编码问题
- 让 Agent 在副本上做日常管理任务并逐项审核修改
- 本地加载 GGUF 模型而不依赖云端服务

## 场景标签

`聊天机器人` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **A local-first AI workspace for Windows.**
> L19: - **Your models, on your machine.** Use models served by Ollama, or point
> L31: - **An agent that works on a copy.** Agent mode is off until you turn it on.

## 星数曲线

```mermaid
xychart-beta
    title "dovvnloading/Cortex 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-12-04", "2026-12-10", "2026-12-12"]
    y-axis "stars" 35 --> 38
    line [37, 36, 37, 37]
```

2026-11-13 37 → 2026-12-12 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `a81bbd160006` · [字段定义](../../DATASET.md)*
