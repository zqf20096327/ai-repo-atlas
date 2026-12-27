# adhikasp/mcp-client-cli

⭐ 675 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/adhikasp/mcp-client-cli) · 个人维护

**终端里运行 LLM 提示与 MCP 服务器的命令行客户端**

一个 Python 编写的 CLI 程序，用于在终端运行 LLM 提示并实现 MCP（Model Context Protocol）客户端，可连接任意 MCP 兼容服务器。定位为 Claude Desktop 之外的替代客户端，支持配置 OpenAI、Groq 等云端模型或本地 LLM。功能覆盖管道输入、图像多模态分析、提示模板、工具调用（可配置需确认的工具）、会话续接、剪贴板内容读取；提供 --list-tools/--list-prompts 等自检命令，非交互 stdin 下的工具审批默认拒绝执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 MCP 客户端，支持本地与远程（Streamable HTTP/SSE）MCP 服务器
- 支持管道输入文本与图像，多模态 LLM 分析
- 工具调用可配置 requires_confirmation 人工确认
- 提示模板、会话续接（c 前缀）与剪贴板内容处理

## 适用场景

- 在终端直接向 LLM 提问并调用 MCP 工具获取结果
- 用管道把文件、图像、剪贴板内容交给多模态模型分析
- 在 bash 脚本中集成 LLM 调用（--no-intermediates）
- 需要 Claude Desktop 之外的 MCP 客户端时使用

## 场景标签

 · 领域:LLM 基础设施/客户端工具

## 证据(README 行号)

> L3: A simple CLI program to run LLM prompt and implement Model Context Protocol (MCP) client.
> L7: This act as alternative client beside Claude Desktop. Additionally you can use any LLM provider like OpenAI, Groq, o
> L13: 1. With Python 3.12 or newer, install via pip:

## 星数曲线

```mermaid
xychart-beta
    title "adhikasp/mcp-client-cli 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-16", "2026-11-26", "2026-12-19", "2026-12-26", "2026-12-27"]
    y-axis "stars" 674 --> 677
    line [675, 676, 675, 676, 675, 676, 675, 675]
```

2026-11-07 675 → 2026-12-27 675（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `63ede3900b0e` · [字段定义](../../DATASET.md)*
