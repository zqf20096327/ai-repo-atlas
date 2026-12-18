# samkerrcode/opengent

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/samkerrcode/opengent) · [官网](https://opengent.app) · 个人维护

**macOS/Windows 桌面 AI Agent 框架：沙箱隔离+工具权限控制**

开源桌面 AI Agent 应用，提供 macOS 与 Windows 桌面版及 CLI。用户交任务后由模型调用工具执行：读写文件、运行命令、画图、生成交互页面。核心机制包括 OS 级沙箱（macOS Seatbelt、Windows BaseContainer）、Rust 层强制执行的每工具 Allow/Ask/Disable 权限、私有工作空间与按聊天隔离的附件。支持本地模型（Ollama 等 OpenAI 兼容端点）与托管模型（API key 自带），聊天数据存本地磁盘、密钥存 OS keychain、无遥测。安装包暂未签名，macOS 需清除 quarantine 标志。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生适配 OpenAI/Gemini/Anthropic/xAI 及任意 OpenAI 兼容端点，可中途切换模型
- OS 内核级沙箱执行 shell 命令，网络按域名白名单经代理放行
- MCP 服务器接入（stdio/HTTP+OAuth），每工具权限在 Rust 分发层强制执行
- Agent 与定时调度、无头 CLI、内置模拟 provider 免账号试用

## 适用场景

- 个人本地运行 AI Agent 处理文件与命令任务且不依赖账号订阅
- 企业仅接入已批准的模型网关与 MCP 服务器并固化工具权限
- 把成熟工作流封装为定时或脚本触发的 Agent
- 安全团队审计源码后内部部署自动化助手

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L17: OpenGent is an open-source desktop AI agent for macOS and Windows. Give it a task and it gets
> L50: - **Model-agnostic.** Native adapters for OpenAI, Google Gemini, Anthropic and xAI, plus any
> L78:  Each tool is *Allow*, *Ask*, or *Disable*. Permissions are enforced in Rust at dispatch,

## 星数曲线

```mermaid
xychart-beta
    title "samkerrcode/opengent 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-18"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-18 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `68ce8ad526f8` · [字段定义](../../DATASET.md)*
