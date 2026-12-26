# melih-unsal/nightskill

⭐ 86 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/melih-unsal/nightskill) · [官网](https://melih-unsal.github.io/nightskill/) · 个人维护

**让 agent 学一次应用后转成免模型调用的 MCP 工具与技能**

自动化工具：agent（如 Claude Code 经 Playwright MCP）对网页或桌面应用操作一次后，nightskill 在后台将其转化为带类型参数的 MCP 工具与 Agent Skills，并在应用副本上测试两次通过才算验证。之后可一条命令对 CSV/Excel 批量执行且不调用模型，或以一句话由小模型选参数。支持无 API 的应用，提供 heal 修复失效工具、policy 控制可执行操作。学习阶段需模型且计费，工具调用速度取决于应用本身。以 Python 包分发，需 Python 3.12+，无需 Docker。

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

- agent 操作一次即可生成经测试的 MCP server、技能与运行报告
- 学习后的命令/工具运行不调用模型，支持 CSV/Excel 逐行批量与断点不重复录入
- 自动探索无 API 的网页与桌面应用，读取 accessibility tree 或 DOM，仅在必要时调用视觉模型
- 工具失效时 nightskill heal 定位并重新学习；支持 policy 设置可执行范围

## 适用场景

- 让 Claude Code/Codex 反复操作某个内部后台或无 API 的应用
- 把 agent 已完成的操作固化为命令，对整张表格批量执行
- 为 OpenClaw 等 agent 提供已学工具以降低模型成本
- 对 GIMP、LibreOffice Calc 等桌面软件生成可调用的工具集

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L43: nightskill explores a web or desktop app, even one with no API, and writes an MCP server for it: tools such as "add
> L44: customer" or "export the image", each tested on the real app. Claude Code, Codex, Gemini CLI, OpenClaw or any
> L124: 2. **Write.** What they found becomes tools with typed arguments, and Agent Skills that say when to use them.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `703024447b25` · [字段定义](../../DATASET.md)*
