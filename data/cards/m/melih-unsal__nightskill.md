# melih-unsal/nightskill

⭐ 91 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/melih-unsal/nightskill) · [官网](https://nightskill.web.app/) · 个人维护

**把无 API 的网页/桌面应用探索后生成 MCP 工具供 agent 使用**

通过屏幕（可访问性树或 DOM）探索应用，自动编写带类型参数的 MCP server 与 Agent Skills，并在真实应用上测试每个工具，只发布测试通过的工具；应用更新后可用 heal 修复失效工具。工具为纯 Python 代码，学成后运行无需调用模型。面向 Claude Code、Codex、Cursor 等 MCP 客户端用户。限制：Windows/macOS 为实验性，学习耗时耗钱（默认预算 $0.50），工具速度受限于应用本身，学习时屏幕文本会发给模型提供商（除非用本地模型）。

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

- 探索应用屏幕（可访问性树/DOM）自动生成 MCP 工具与 Agent Skills
- 工具须在真实应用上测试通过才发布，附失败原因报告
- 学成的工具为纯 Python 代码，运行无需模型调用与 API 成本
- hub 提供 23 个已学成的应用、369 个工具（GIMP、LibreOffice、OBS 等）

## 适用场景

- 反复使用某个无 API、无源码的应用并让 agent 操作它
- 把 agent 完成过的任务保存为可重复运行、零模型成本的 job
- 为 GIMP、HomeBank 等已学成的应用直接安装现成工具集

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  It explores an app through its screen, writes an MCP server and Agent Skills for it, and tests every tool on the re
> L48: 2. **Write.** What they found becomes MCP tools with typed arguments, in plain Python you can read.

## 星数曲线

```mermaid
xychart-beta
    title "melih-unsal/nightskill 星数(近 13 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 31 --> 94
    line [36, 43, 49, 56, 62, 71, 79, 85, 86, 87, 88, 89, 89]
```

2026-12-18 36 → 2027-01-02 89（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `fca4f509608f` · [字段定义](../../DATASET.md)*
