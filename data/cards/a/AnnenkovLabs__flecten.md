# AnnenkovLabs/flecten

⭐ 21 · Rust · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/AnnenkovLabs/flecten) · 组织维护 · 中文 README

**面向开发者的编码 agent 桌面工作台：对话与后台执行并行**

Flecten 是一个运行编码 agent 的桌面工作台，支持 Windows/Linux/macOS。Talker 与用户对话（宣称亚秒回复），Worker 在后台读取文件、写补丁、运行测试、派生并行子 agent；回复内嵌可交互 HTML 卡片（表格、按钮、开关）把用户选择回传给模型。Twin 功能从 Claude Code、Cursor 等本地历史导入示例，学习用户代码标准并对 agent 结果做把关。内置 IDE、AST+BM25 代码搜索、命令级回滚、热加载模块。当前版本 0.3.0 Beta，AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Talker/Worker 双通道架构：对话与后台编辑、测试并行
- 回复内嵌交互式 HTML 卡片，点击结果直接回传给模型
- Twin 从 10 种工具的本地历史导入示例学习用户偏好
- AST + BM25 搜索与内置 IDE、文件和命令级回滚

## 适用场景

- 在与编码 agent 对话的同时让它后台执行重构
- 让 AI 依照个人代码风格自动评审和拦截产出
- 在一个窗口内完成对话、查看变更、终端操作与 IDE 编辑

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L10:  While Talker talks with you, Worker works for you.
> L30: |**Interactive HTML Answers** Don't just read answers, click them. Sortable tables, tabs, and buttons send your pic
> L95: Choose which local histories to import from Claude Code, Codex, Cursor, Oh My Pi, Kilo Code, DeepSeek Harness, Open

## 星数曲线

```mermaid
xychart-beta
    title "AnnenkovLabs/flecten 星数(近 9 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-19", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 11 --> 22
    line [12, 13, 15, 16, 17, 18, 19, 20, 21]
```

2026-11-29 12 → 2026-12-28 21（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `80002ad6eb17` · [字段定义](../../DATASET.md)*
