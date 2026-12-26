# HMAKT99/AKF

⭐ 26 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/HMAKT99/AKF) · [官网](https://akf.dev) · 个人维护

**审计编码代理声明与实际运行的凭证文件格式与 CLI**

AKF 是一个在文件内携带信任元数据的格式与 CLI 工具：akf receipts 命令读取本机上 Claude Code、Cursor 等 25 种编码代理的历史日志，比对命令的声明与真实退出码，找出隐藏失败；akf init --git-hooks 通过 hook 将每次测试/构建运行记录到 .akf/receipts.jsonl。还提供 stamp/check 信任标签、可重放的 probe 配方、MCP server（11 个工具）、agent skill 及多格式嵌入（docx/pdf/html/png 等）。凭证为本地未签名文件，有 shell 权限的代理仍可伪造。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 25 种编码代理的本地日志，比对声明退出码与实际运行
- hook 将每次测试/构建/类型检查运行记录到 .akf/receipts.jsonl
- stamps 支持可重放 probe 配方（REFUTED/UNREPLAYABLE 判定）
- 提供 MCP server、agent skill，并可嵌入 docx/pdf/html/png 等格式

## 适用场景

- 审查编码代理是否把失败的测试报告为通过
- 为 PR 附上实际运行过哪些命令的 Markdown 记录
- 跨会话/跨工具为 AI 生成文件携带验证与来源元数据

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L37: What did your coding agent *claim*, and what did it *actually run*? One command, no setup, nothing sent anywhere:
> L89: Receipts are written by the hook from the harness record, not from what the model says. They are AKF units, so any 
> L206: ## MCP Server

## 星数曲线

```mermaid
xychart-beta
    title "HMAKT99/AKF 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-07", "2026-12-24", "2026-12-26"]
    y-axis "stars" 21 --> 27
    line [22, 23, 24, 25, 26, 26]
```

2026-11-27 22 → 2026-12-26 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7e41e6e16932` · [字段定义](../../DATASET.md)*
