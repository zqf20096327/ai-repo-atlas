# melih-unsal/nightskill

⭐ 87 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/melih-unsal/nightskill) · [官网](https://nightskill.web.app/) · 个人维护 · 中文 README

**把无 API 的网页/桌面应用变成经过测试的 MCP 工具**

命令行工具（附带桌面应用）：通过一次性演示或 AI 助手操作应用，探索其可访问性树/DOM 并自动生成带类型参数的 MCP 工具与 Agent Skills，工具须在应用副本上连续两次测试通过才算验证。学习阶段用一次模型，之后的命令运行不再调用模型；支持自然语言句子由小模型选输入。生成的工具可被 Claude Code、Codex、Gemini CLI、OpenClaw 等 MCP 客户端调用，支持 CSV/Excel 批量逐行执行、任务分享链接与应用变更后的 heal 修复。需要 Python 3.12+，首次启动下载约 210 MB 浏览器，无需 Docker。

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

- 探索应用后自动生成 MCP server、测试、skill 与运行报告，均为可读的普通文件
- 学习用一次模型，之后命令运行 0 token，表格批量执行零模型成本
- 工具在应用副本上连续两次测试通过才计入验证，失败的排除并说明原因
- nightskill job share 生成自包含链接，接收方无需 Claude 与 API key 即可运行

## 适用场景

- 把每天在 CRM 后台重复录入客户的操作固化为一条命令
- 给无 API 的桌面应用（如 HomeBank/GIMP）写 MCP 工具供 agent 调用
- 把学到的任务分享给同事，对方在干净环境零成本复现
- 用 CSV/Excel 批量逐行执行已固化的操作

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L30: **Your AI does the job once. After that, it's one command, no model, $0.** This is the command line tool that the a
> L80: nightskill explores a web or desktop app, even one with no API, and writes an MCP server for it: tools such as "add
> L81: customer" or "export the image", each tested on the real app. Claude Code, Codex, Gemini CLI, OpenClaw or any
> L164: 4. **Use, and repair.** The tools are a normal MCP server. When the app changes, `nightskill heal` finds the broke

## 星数曲线

```mermaid
xychart-beta
    title "melih-unsal/nightskill 星数(近 11 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 31 --> 92
    line [36, 43, 49, 56, 62, 71, 79, 85, 86, 87, 87]
```

2026-12-18 36 → 2026-12-30 87（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `cc2b44621ea1` · [字段定义](../../DATASET.md)*
