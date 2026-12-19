# liliu-z/stashbase

⭐ 1,530 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/liliu-z/stashbase) · [官网](https://stashbase.ai) · 个人维护

**本地优先 AI 工作区：沉淀指令模板与历史成果，供 coding agent 复用**

Electron 桌面应用，把常用指令、模板与过往工作以本地 Markdown 文件形式保存，在 Claude Code、Codex、Antigravity 及内置 StashBase Agent 间共享上下文；支持在 Chat 中让 agent 起草内容、按 Keep/Undo 逐条审阅文档改动、通过内置或外部 MCP 客户端读写项目文件。PDF/Word 提取与 OCR 在本地运行；agent 对话经由用户自有 provider 账号或官方托管的模型网关（Anthropic 直连、OpenRouter 分发）。提供 macOS/Windows/Linux 安装包与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 指令、模板与历史工作以可审阅编辑的本地文件保存
- 同一项目上下文在 Claude Code、Codex、Antigravity 与内置 Agent 间共享
- Markdown 文档逐条 Keep/Undo 审阅 agent 改动
- 对外暴露 MCP 连接配置，供外部 MCP 客户端读写项目文件

## 适用场景

- 反复撰写 LinkedIn 帖子、客户汇报等重复性内容时复用上下文
- 把项目资料整理成模板，让 agent 沿用既有版式继续产出
- 用本地文件集中管理给多个 agent 使用的指令与背景材料

## 场景标签

`AI 写作` `知识库管理` · 领域:内容生成

## 证据(README 行号)

> L10: StashBase is a free, open-source desktop workspace for recurring work. Keep your
> L104: To use an external MCP client, keep StashBase running and copy the connection
> L105: configuration from `Settings → Advanced → External apps (MCP)` into that

## 星数曲线

```mermaid
xychart-beta
    title "liliu-z/stashbase 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1302 --> 1550
    line [1322, 1330, 1337, 1346, 1350, 1354, 1359, 1362, 1367, 1379, 1433, 1442, 1447, 1454, 1460, 1463, 1476, 1481, 1487, 1495, 1499, 1508, 1514, 1527, 1530]
```

2026-11-13 1,322 → 2026-12-19 1,530（+208）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 low · 依据 README sha `6c35383209f7` · [字段定义](../../DATASET.md)*
