# floorianmb/tidywise

⭐ 14 · Swift · MIT · 推送 2026-12-22 · [GitHub](https://github.com/floorianmb/tidywise) · 个人维护

**Mac 本地 AI 自动整理散落文件为主题文件夹**

一款 macOS 菜单栏应用：扫描 Downloads、Documents、Desktop 等目录中的散落文件，由本地模型读取内容给出主题建议，用户确认后移动（也可设置自动移动），所有操作可撤销。模型经 Ollama（默认）或 LM Studio/mlx-lm/llama.cpp 的本地服务器运行，数据不出本机。提供规则学习、重名建议、重复文件清理、最近文件检索，并内置 MCP 服务器供 Claude Code、Codex 等助手只读查询归档。需 Apple silicon、macOS 14+、8GB 内存，另需安装 Python 3.12+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地模型分类文件，默认走 Ollama，可切换 LM Studio/mlx-lm/llama.cpp
- 每次移动记录于 moves.jsonl 并可一键撤销
- 内置 MCP 服务器，供 Claude Code/Codex/OpenCode 等只读检索归档
- 根据用户纠正学习规则，连续三次同类选择后提议新规则或新主题

## 适用场景

- 自动整理 Downloads/Desktop 里堆积的散落文件
- 让 AI 助手用自然语言检索已归档的文件
- 无云端依赖的隐私文件分类流程

## 场景标签

 · 领域:效率工具/文件管理

## 证据(README 行号)

> L3: **Sorts the loose files on your Mac into topic folders – with an AI that runs only on your Mac.**
> L177: - **Nothing leaves your Mac.** Tidywise only talks to a model server on this Mac (Ollama, or the server you
> L225: Tidywise includes an MCP server, so an AI assistant can look things up in your archive: *"find the invoice from

## 星数曲线

```mermaid
xychart-beta
    title "floorianmb/tidywise 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-23", "2026-12-30"]
    y-axis "stars" 9 --> 15
    line [10, 11, 13, 14, 14]
```

2026-12-01 10 → 2026-12-30 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `fd5eece48f62` · [字段定义](../../DATASET.md)*
