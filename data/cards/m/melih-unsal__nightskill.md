# melih-unsal/nightskill

⭐ 62 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/melih-unsal/nightskill) · [官网](https://melih-unsal.github.io/nightskill/) · 个人维护

**把无 API 的网页/桌面应用学习成已测试的 MCP 工具与 Agent 技能**

nightskill 在沙盒中自动探索一个网页或桌面应用（无需 Docker、无需该应用提供 API），为其生成 MCP 服务器与 Agent Skills 文件；每个工具须在应用的全新副本上测试连续通过两次才会交付，未通过的连同原因写入报告。工具读取无障碍树而非截图，按预算停止。提供 approve 审批、audit 日志、heal 自修复、record 演示教学与 hub 共享机制，并支持导出 OpenAPI、OpenAI/Anthropic 工具 schema、CLI 或 REST 服务。以 PyPI 包分发，面向使用 Claude Code、Codex、Gemini CLI 等 MCP 客户端的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 沙盒中自主探索应用并生成带测试的 MCP 工具，工具须连续两次测试通过才交付
- 读取无障碍树而非截图，每次运行有预算上限
- approve 审批、audit 日志、heal 自修复与 schedule 定期检修
- hub 共享已学习的应用，安装时校验 SHA-256

## 适用场景

- 让编码 Agent 通过一次工具调用操作 GIMP 等无 API 的桌面软件
- 为内部后台系统生成可被 Claude Code/Codex 调用的自动化工具
- 从 Slack/WhatsApp 远程触发并审批应用自动化任务
- 夜间自动检测并修复因应用更新而失效的工具

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: nightskill explores a web or desktop app in a sandbox and writes an MCP server and Agent Skills for it. A tool
> L14: ships only when its test passed twice on a fresh copy of the app. Claude Code, Codex, Gemini CLI or any MCP client
> L39: - **Works with your agent.** Claude Code, Codex, Gemini CLI, Copilot CLI or any MCP client; export to OpenAPI,

## 星数曲线

```mermaid
xychart-beta
    title "melih-unsal/nightskill 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 34 --> 64
    line [36, 43, 49, 56, 62]
```

2026-12-18 36 → 2026-12-22 62（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `04850568cc13` · [字段定义](../../DATASET.md)*
