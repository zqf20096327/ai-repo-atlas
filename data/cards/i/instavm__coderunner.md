# instavm/coderunner

⭐ 903 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/instavm/coderunner) · [官网](https://instavm.io) · 个人维护

**在本地设备运行沙箱 AI 助手并为其他 agent 提供沙箱与文件搜索**

CodeRunner 运行在用户自己的电脑上：安装时读取芯片与内存自动挑选并下载合适的本地模型（自带 llama.cpp，无需另装运行时），助手在带桌面和 Chrome 的 Linux 沙箱 VM 内规划、浏览并执行代码，屏幕实时可见且用户可随时接管。付费、发送、删除等敏感操作需用户审批。沙箱通过带令牌认证的 MCP 服务器向 Claude Code、Codex、Gemini CLI 等客户端开放，另提供本地文件索引搜索（语义+关键词混合）供其他 agent 调用。macOS 26（Apple silicon）或 Linux Docker 可安装，Apache 2.0 许可。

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

- 读取硬件自动选型本地模型，自带 llama.cpp 或可切换 Ollama
- Linux 沙箱 VM 可实时观看并接管，敏感操作需审批
- 通过 MCP 向 Claude Code/Codex/Gemini CLI 等提供沙箱执行
- 本地文件索引搜索：语义+关键词， secrets 与隐私文件不索引

## 适用场景

- 让 AI 助手在本地 VM 里自主完成研究型任务
- 给 Claude Code 等 agent 提供安全的代码执行沙箱
- 在本地对文档、笔记、截图等内容做语义搜索
- 对联网浏览任务做审批与网络边界控制

## 场景标签

`AI 助手` `语义搜索` · 领域:对话与助手

## 证据(README 行号)

> L8: The sandbox also serves your own agents: Claude Code, Codex and others can run code in it over MCP.
> L26: - You do not need a model runtime. Setup fetches its own `llama.cpp`: on a Mac with a Core ML embedding model, on L
> L71: Code runs in a Linux VM (Apple `container` on macOS 26, Docker elsewhere) with an authenticated MCP server and a `/

## 星数曲线

```mermaid
xychart-beta
    title "instavm/coderunner 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-18", "2026-11-23", "2026-12-05"]
    y-axis "stars" 895 --> 905
    line [898, 896, 901, 902, 903, 904, 903, 903]
```

2026-11-02 898 → 2026-12-05 903（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `058a77382f36` · [字段定义](../../DATASET.md)*
