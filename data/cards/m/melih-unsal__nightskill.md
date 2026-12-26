# melih-unsal/nightskill

⭐ 86 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/melih-unsal/nightskill) · [官网](https://melih-unsal.github.io/nightskill/) · 个人维护

**把任意应用一次性学成 MCP 工具和技能的命令行工具**

nightskill 由 agent 探索 Web 或桌面应用（含无 API 的应用），为其生成带类型参数的 MCP 工具与 Agent Skills，每个工具需在应用新副本上连续两次测试通过才算验证；学习时用模型一次，之后运行工具不再调用模型。工具为普通 MCP server，可连接 Claude Code、Codex、Gemini CLI 等客户端；应用变更后用 nightskill heal 修复失效工具。通过 uv/pipx/pip 安装，需 Python 3.12+，无 Docker；重复任务可用 job save 固化为单条命令。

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

- 为无 API 的 Web/桌面应用生成经测试的 MCP 工具
- 学习后运行不再调用模型（job save/run 单命令复现）
- 读取 accessibility tree 或 DOM，仅在不足时调用视觉模型
- heal 命令在应用变更后仅重新学习失效工具

## 适用场景

- 把重复操作的应用任务固化成一条命令反复执行
- 让 Claude Code/Codex 等客户端直接调用应用工具而非循环截图
- 按 CSV/Excel 逐行批量录入应用数据且不计模型费用

## 场景标签

`Agent 框架` `浏览器自动化` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L13: nightskill explores a web or desktop app, even one with no API, and writes an MCP server for it: tools such as "add
> L99: 4. **Use, and repair.** The tools are a normal MCP server. When the app changes, `nightskill heal` finds the broken

## 星数曲线

```mermaid
xychart-beta
    title "melih-unsal/nightskill 星数(近 9 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 31 --> 91
    line [36, 43, 49, 56, 62, 71, 79, 85, 86]
```

2026-12-18 36 → 2026-12-26 86（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6ea67d0df5bc` · [字段定义](../../DATASET.md)*
