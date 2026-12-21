# melih-unsal/nightskill

⭐ 56 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/melih-unsal/nightskill) · [官网](https://melih-unsal.github.io/nightskill/) · 个人维护

**把无 API 的应用一键学习为已测试的 MCP 工具**

nightskill 在沙箱中探索 Web 或桌面应用（含无 API 的应用），为其生成 MCP 服务器与 Agent Skills；工具仅在应用新副本上连续两次测试通过后才交付，删除/发送/发布类调用默认等待 nightskill approve 审批并记录审计日志。支持 nightskill record 示范式教学、heal 自修复、hub 共享（SHA-256 校验），可导出为 OpenAPI、OpenAI/Anthropic 工具 schema、CLI 或 REST 服务器。无需 Docker，通过 PyPI 安装，面向使用 Claude Code、Codex、Gemini CLI 等 MCP 客户端的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 沙箱中学习应用并生成 MCP 服务器与 Agent Skills，工具需两次测试通过才交付
- 审批与审计机制：删除/发送/发布类调用等待 nightskill approve 并记录日志
- record 示范式生成工具、heal 自修复、hub 共享已学习的应用
- 可导出 OpenAPI、OpenAI/Anthropic 工具 schema、CLI 或 REST 服务器

## 适用场景

- 让 Claude Code 等编码代理以单次工具调用操作内部后台或桌面程序
- 为无 API 的旧系统快速生成可测试的自动化工具
- 夜间定时（schedule）测试并修复应用工具，diff 查看变更
- 在 Slack 或 WhatsApp 上运行并审批代理任务

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12: nightskill explores a web or desktop app in a sandbox and writes an MCP server and Agent Skills for it. A tool
> L38: - **Works with your agent.** Claude Code, Codex, Gemini CLI, Copilot CLI or any MCP client; export to OpenAPI,

## 星数曲线

```mermaid
xychart-beta
    title "melih-unsal/nightskill 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 34 --> 58
    line [36, 43, 49, 56]
```

2026-12-18 36 → 2026-12-21 56（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f120b70f6813` · [字段定义](../../DATASET.md)*
