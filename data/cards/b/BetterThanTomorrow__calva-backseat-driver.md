# BetterThanTomorrow/calva-backseat-driver

⭐ 66 · Clojure · MIT · 推送 2026-11-29 · [GitHub](https://github.com/BetterThanTomorrow/calva-backseat-driver) · [官网](https://marketplace.visualstudio.com/items?itemName=betterthantomorrow.calva-backseat-driver) · 个人维护

**给 VS Code AI 代理提供 Clojure REPL 工具的扩展/MCP 服务器**

VS Code 扩展，将 Calva 的 Clojure 工具暴露给 AI 代理：Copilot 走 VS Code LM Tools、Cursor 走 add-MCP-server API、ECA 自动写入配置，其余代理经 MCP 接入。提供代码求值、结构化文件编辑、括号平衡（Parinfer）、符号与 clojuredocs.org 查询等工具，并以内置 Skills 提供使用说明；求值结果可按长度与深度限制以控制上下文占用。前提是安装 VS Code、Calva 与任一 MCP 客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Evaluate Code 工具：AI 可操作 Calva 连接的全部 REPL 会话（含 shadow-cljs 构建）
- 结构化编辑工具：创建/追加/替换顶层 form，自动括号平衡与格式化
- 以 MCP 服务器形式供 Claude Code 等任意 MCP 客户端使用
- 求值结果长度/深度限制防止撑爆代理上下文

## 适用场景

- 让 Copilot/Claude Code 直接在 REPL 中调查和求值 Clojure 代码
- AI 代理对 Clojure 文件做结构化批量编辑
- 派多个并行子代理在共享 REPL 上协作调查问题

## 场景标签

 · 领域:开发工具/AI 编程辅助

## 证据(README 行号)

> L3: Clojure tools for the AI agents you use with VS Code: Copilot, Cursor, Claude Code, ECA, and any other agent that sp
> L9: Backseat Driver gives VS Code AI harnesses access to Calva's Clojure tools these ways:

## 星数曲线

```mermaid
xychart-beta
    title "BetterThanTomorrow/calva-backseat-driver 星数(近 6 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-30"]
    y-axis "stars" 62 --> 67
    line [64, 65, 63, 65, 66, 66]
```

2026-10-28 64 → 2026-11-30 66（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `fd4bf0f891f7` · [字段定义](../../DATASET.md)*
