# taracodlabs/aiden

⭐ 917 · TypeScript · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/taracodlabs/aiden) · [官网](https://aiden.taracod.com) · 个人维护

**个人开发的自主 AI agent 运行时：跨文件/终端/浏览器执行多步任务**

以 npm 包发布的本地自主 agent 运行时：给定目标后可规划多步任务，操作文件、shell、浏览器（Playwright/Chromium）、API、MCP 服务器与代码仓库，并在完成后产出 Evidence、Verification 与 Proof 等记录以核验结果。支持 Jobs/Attempts/Effects 的任务追踪、风险分级审批、预算控制、子代理委派、daemon 模式的文件/定时/邮件/webhook 触发，以及 Discord/Slack/Telegram 等消息通道接入。当前 npm 发布仅覆盖 Windows x64 与 Node.js 20/22，桌面安装包与 Linux/macOS 分发走独立发布线。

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

- 多步任务执行与失败恢复：Plans、Approvals、Evidence、Verification、Proof 分离追踪
- 支持文件、终端、浏览器（Playwright/Chromium）、MCP 服务器与消息通道等工具面
- BYOK 多模型接入（Groq/Anthropic/OpenAI/Gemini/Ollama）与订阅 OAuth 登录
- daemon 触发器响应文件、定时、邮件与 webhook；支持子代理并行工作

## 适用场景

- 让 agent 检查代码仓库、定位失败测试根因并修复验证
- 自动检索资料对比来源并生成结构化报告
- 通过文件监控或 webhook 触发后台自动化流程
- 将大任务拆分给子代理并行执行后合并结果

## 场景标签

`Agent 框架` `浏览器自动化` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L94: > **Aiden is an autonomous AI engine for real computer work.** It can plan multi-step jobs, use your files, termina
> L140: - **Let it use real tools.** It can work with files, shell commands, code, browser workflows, APIs, MCP servers, a
> L182: This npm release covers Windows x64 on Node.js 20 and 22. It retains the security fixes from v4.21.3. Desktop inst

## 星数曲线

```mermaid
xychart-beta
    title "taracodlabs/aiden 星数(近 12 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 883 --> 920
    line [886, 887, 899, 909, 910, 912, 913, 915, 916, 915, 917, 917]
```

2026-11-18 886 → 2026-12-17 917（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `38a95c13d1c9` · [字段定义](../../DATASET.md)*
