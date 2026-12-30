# yaowen51888-rich/lumencode

⭐ 38 · JavaScript · 推送 2026-12-28 · [GitHub](https://github.com/yaowen51888-rich/lumencode) · 个人维护 · 中文 README

**开发者用量分析 CLI：量化 AI 编码工具写了多少代码、花了多少钱**

读取本机 20 款 AI 编码工具（Claude Code、Codex、Copilot 等）的本地会话日志，统计 Token、费用与 AI 代码贡献度，支持行级归因（通过工具 hook 记录编辑步骤）、600+ 模型定价成本估算、Web 界面下钻与 Markdown/飞书/钉钉三格式周报，另提供 MCP Server 暴露 7 个分析工具供 Claude Code/Cursor 等客户端调用。需 Node.js ≥20，且本机至少装有一款被支持的工具并产生过日志。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一读取 20 款 AI 编码工具的本地日志并跨工具对比
- 行级 AI 归因：hook 步骤追踪，标记每行代码来源工具/会话
- 600+ 模型内置定价 + Portkey API 兜底的成本估算
- 内置 MCP Server，暴露 7 个分析工具

## 适用场景

- 生成含 AI 贡献行数与成本数据的周报
- 统计团队/个人使用各 AI 编码工具的 Token 花费
- 下钻查看某个提交中哪些行由 AI 编写及证据

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9:  AI 编码助手使用分析 —— 一行命令，看清 AI 到底帮你写了多少代码
> L54: 20 款 AI 编码工具，全部 ✅ 完整支持（会话级 / Token 级 / 模型级统计）。
> L190: |`mcp`|启动 MCP Server，供 Claude Code / Cursor 等调用（详见 MCP Server）|

## 星数曲线

```mermaid
xychart-beta
    title "yaowen51888-rich/lumencode 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-30"]
    y-axis "stars" 37 --> 40
    line [39, 38, 38]
```

2026-12-01 39 → 2026-12-30 38（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `913291312aee` · [字段定义](../../DATASET.md)*
