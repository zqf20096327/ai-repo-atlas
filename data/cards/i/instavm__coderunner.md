# instavm/coderunner

⭐ 905 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/instavm/coderunner) · [官网](https://instavm.io) · 组织维护

**本地运行的沙箱 AI 助手，可托管其他 coding agent**

CodeRunner 在用户自己的设备上运行：安装器读取芯片与内存自动选型并下载本地模型（自带 llama.cpp，可选 Ollama），助手在带桌面和 Chrome 的 Linux VM 沙箱内规划、浏览、运行代码，用户可实时观看并接管屏幕；敏感操作需审批，付费/发送/删除类动作不会自动执行。沙箱同时通过带鉴权的 MCP 服务器向 Claude Code、Codex 等外部 agent 提供代码执行与文件搜索工具。本地文件索引覆盖 PDF、笔记、截图等，且不索引密钥与隐藏目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按硬件自动选择本地模型，可换 Ollama 或自带 Anthropic key 的 Claude
- Linux VM 沙箱内执行任务，屏幕实时可见且可人工接管
- MCP 服务器向 Claude Code/Codex 等提供文件搜索与代码执行工具
- 审批机制：付费、发送、删除、改设置等敏感动作需用户确认

## 适用场景

- 让助手在本机沙箱里做浏览调研并生成带来源的报告
- 为 Claude Code/Codex 提供隔离的代码执行与文件检索环境
- 在本机索引文档、笔记、邮件并做语义+关键词混合检索

## 场景标签

`AI 助手` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L8: The sandbox also serves your own agents: Claude Code, Codex and others can run code in it over MCP.
> L44: - You do not need a model runtime. Setup fetches its own `llama.cpp`: on a Mac with a Core ML embedding model, on L
> L91: Code runs in a Linux VM (Apple `container` on macOS 26, Docker elsewhere) with an authenticated MCP server and a `/

## 星数曲线

```mermaid
xychart-beta
    title "instavm/coderunner 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-12-12", "2026-12-16", "2026-12-18"]
    y-axis "stars" 902 --> 906
    line [904, 903, 904, 905, 905]
```

2026-11-19 904 → 2026-12-18 905（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d009505bd1c9` · [字段定义](../../DATASET.md)*
