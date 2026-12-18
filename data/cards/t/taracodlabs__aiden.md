# taracodlabs/aiden

⭐ 919 · TypeScript · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/taracodlabs/aiden) · [官网](https://aiden.taracod.com) · 个人维护

**自主 AI Agent 工作引擎：跨文件/终端/浏览器执行多步任务**

Aiden 是一个本地优先的自主 Agent 运行时（npm 包，Windows x64，Node.js 20/22）：接收目标后进行多步规划、调用文件、shell、浏览器（Playwright/Chromium）、API、MCP 服务器等工具执行任务，并通过 Jobs/Attempts/Evidence/Verification/Proof 机制记录与验证结果是否真实产出。支持风险分级审批、预算、子代理委托、文件/定时/邮件/Webhook 触发的守护进程模式，以及浏览器 Workbench 与终端 TUI 两种界面。提供 Groq/Anthropic/OpenAI/Gemini/Ollama 等模型接入（BYOK 或订阅登录）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多步任务规划与失败恢复，结果经 Evidence/Verification 机制验证
- 操作文件、终端、浏览器、API、MCP 服务器与消息渠道
- 风险分级审批、预算与权限约束的执行控制
- 支持多模型供应商、ChatGPT OAuth 订阅登录与 Ollama 本地模型

## 适用场景

- 让 Agent 自动修复失败测试并重跑验证
- 调研资料并保存结构化 Markdown 报告
- 通过文件/邮件/Webhook 触发后台自动化流程
- 理解代码库结构并做冲突安全式修改

## 场景标签

`Agent 框架` `浏览器自动化` `编码 Agent` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L94: > **Aiden is an autonomous AI engine for real computer work.** It can plan multi-step jobs, use your files, termina
> L140: - **Let it use real tools.** It can work with files, shell commands, code, browser workflows, APIs, MCP servers, a
> L185: npm install -g aiden-runtime

## 星数曲线

```mermaid
xychart-beta
    title "taracodlabs/aiden 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-12", "2026-12-16", "2026-12-18"]
    y-axis "stars" 884 --> 922
    line [887, 899, 909, 910, 912, 913, 915, 916, 915, 917, 919]
```

2026-11-19 887 → 2026-12-18 919（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `69c58475b40b` · [字段定义](../../DATASET.md)*
