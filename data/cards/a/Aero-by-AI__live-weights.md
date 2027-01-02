# Aero-by-AI/live-weights

⭐ 333 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/Aero-by-AI/live-weights) · [官网](https://aero-by-ai.github.io/live-weights/demo/) · 个人维护 · 中文 README

**运行中本地 LLM 权重的实时编辑与调试工具**

面向本地 LLM 研究者的权重编辑器：在不重载、不训练的前提下，对已运行的 GGUF 模型（Gufo 或 llama.cpp/llama-server 引擎）在内存中直接读写张量，支持断点式调试器（逐层暂停/修改/步进）、激活追踪、专家扫描、最小编辑搜索（Pulse）与编辑导出回 GGUF。以 Python 服务器+浏览器面板形式运行，目前仅支持 Linux，需 root，服务端无密码认证。部分工具依赖 Gufo 补丁与 gdb/gcc。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 运行中直接编辑张量并可从磁盘 GGUF 恢复
- 外部附加式调试器：逐层暂停、修改状态、步进续跑
- Pulse 流程自动定位并搜索最小有效编辑
- MCP 服务器支持外部 agent 只读访问（编辑被拒绝）

## 适用场景

- 调试本地模型给出错误答案的层间原因
- 做机制可解释性与激活导向实验
- 让模型在沙箱中对自己权重做受控实验
- 将验证过的编辑导出为新的 GGUF 文件

## 场景标签

 · 领域:LLM 工具/模型调试与可解释性

## 证据(README 行号)

> L26: **live-weights** lets you change the weights of a local LLM while it is running. Ask a question, change a number, a
> L76: Breakpoints for a language model. The Debugger attaches from outside to an engine that is already running, like gdb
> L154: - **Outside the sandbox:** register `mcp_server.py` as a stdio MCP server. There, an agent can only read and measu

## 星数曲线

```mermaid
xychart-beta
    title "Aero-by-AI/live-weights 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 354
    line [6, 9, 12, 120, 163, 266, 299, 323, 323]
```

2026-12-24 6 → 2027-01-02 323（+317）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `dc92f30c1831` · [字段定义](../../DATASET.md)*
