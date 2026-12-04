# gia-uh/lovelaice

⭐ 57 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/gia-uh/lovelaice) · 个人维护

**终端与编辑器中的本地优先编码 Agent 工具**

面向终端与编辑器的编码 Agent：以原生工具调用 ReAct 循环驱动 read/bash/write/edit/glob/list_dir 工具操作代码。提供三种运行方式：一次性命令流式输出、通过 ACP v1 协议作为 stdio 服务器被 Zed 等客户端驱动、或以 Python 库形式嵌入。通过 `.lovelaice.py` 配置文件锚定工作区并注册自定义工具，支持 MCP stdio 服务器接入、OpenRouter 推理透传，以及基于 context_window 的上下文压缩策略。MIT 许可，pipx 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种运行方式：一次性命令、ACP v1 stdio 服务器、Python 库嵌入
- 内置 bash/read/write/edit/glob/grep/fetch 工具，支持 @config.tool 自定义扩展
- 支持 MCP stdio 服务器接入与 per-session MCP 工具
- 上下文压缩策略：CompactionPolicy 定义阈值与有序操作序列

## 适用场景

- 在终端用自然语言驱动 Agent 完成代码读写与命令执行
- 在 Zed 等支持 ACP 协议的编辑器中接入本地编码 Agent
- 以库形式在自己的 Python 项目中嵌入 Agent 引擎
- 为长对话场景配置上下文压缩与 token 预算

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: A sovereign, local-first coding agent for the terminal. A native
> L9: - **ACP server** — `lovelaice-acp` speaks the official

## 星数曲线

```mermaid
xychart-beta
    title "gia-uh/lovelaice 星数(近 2 点)"
    x-axis ["2026-11-01", "2026-12-04"]
    y-axis "stars" 56 --> 58
    line [57, 57]
```

2026-11-01 57 → 2026-12-04 57（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `680f47a712e4` · [字段定义](../../DATASET.md)*
