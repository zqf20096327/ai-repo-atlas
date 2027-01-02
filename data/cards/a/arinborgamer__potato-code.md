# arinborgamer/potato-code

⭐ 11 · PowerShell · MIT · 推送 2026-12-31 · [GitHub](https://github.com/arinborgamer/potato-code) · 个人维护

**为开发者提供的终端编程 Agent，用 Blood 语言原生编写**

运行于 Windows/Linux 终端的编程 Agent，源代码以 Blood 语言编写，Windows x64 客户端 1.94 MiB。支持 Ollama、Anthropic、OpenAI、NVIDIA NIM、Groq、OpenRouter 与自定义 API 端点七类提供方。核心机制包括：编辑差异（diff）审查与分级工具审批（单次/常驻/拒绝）、JSONL 会话保存与 --resume 续接、按仓库保存的 MEMORY.md 记忆、85% 上下文预算时自动摘要压缩、SKILL.md 技能按需加载，以及通过 stdio 接入 MCP 服务器工具。依赖 Git、Bash、curl 提供分支信息、shell 工具与模型请求。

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

- 七类提供方可选，含本地 Ollama 与自定义 OpenAI/Anthropic 格式端点
- 工具卡片展示 unified diff，编辑/Bash/MCP 分别独立审批
- JSONL 会话保存与 --resume 续接，85% 上下文预算自动压缩摘要
- 启动时自动检查本地 Ollama 模型列表并探测工具调用支持

## 适用场景

- 在本地用 Ollama 小模型对项目文件提出并审批编辑
- 在终端中续接此前的编码会话与工具结果
- 接入 NVIDIA NIM、Groq 等托管 API 进行代码修改
- 通过 MCP 为 Agent 扩展本地工具并逐项审批执行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **A native terminal coding agent written in Blood for Windows and Linux.**
> L9: Choose **Ollama, Anthropic, OpenAI, NVIDIA NIM, Groq, OpenRouter or a custom API**. Review proposed edits, approve c
> L31: - **Tool cards** show arguments, red and green unified diff hunks, and a ✓ or ✗ outcome. A small activity indicator

## 星数曲线

```mermaid
xychart-beta
    title "arinborgamer/potato-code 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2027-01-01 11 → 2027-01-02 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `cd88e51baed1` · [字段定义](../../DATASET.md)*
