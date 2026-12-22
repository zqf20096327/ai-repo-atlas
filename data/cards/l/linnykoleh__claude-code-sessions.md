# linnykoleh/claude-code-sessions

⭐ 5 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/linnykoleh/claude-code-sessions) · 个人维护

**跨项目浏览、搜索并恢复 Claude Code 会话的终端工具**

读取 Claude Code 保存在 ~/.claude 的会话文件，在终端以交互列表展示全部项目的会话：实时状态标记、fzf 全文搜索（含提问与回复）、按列排序、成本与上下文占用显示，回车在原目录恢复会话。附带 `ccs stat` 在浏览器打开使用统计面板，按项目/日期汇总成本、token、agent 时间与使用洞察。安装脚本自动补齐 uv 与 fzf，本地运行，仅每周联网一次获取价格表；依赖 Claude Code 本体，macOS/Linux 可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨项目会话统一列表，回车在原目录恢复会话（防重复恢复保护）
- 标题/项目/分支/日期/对话内容的 fzf 全文搜索与高亮预览
- 按 API 牌价估算每会话成本，`ccs stat` 浏览器统计面板
- 本地运行零依赖，仅联网获取公开价格表，会话内容不外传

## 适用场景

- 在多项目间找回并恢复某次 Claude Code 会话
- 按对话内容搜索『当时让 Claude 做过什么』
- 统计各项目 Claude Code 的成本与 token 用量

## 场景标签

 · 领域:开发者工具/AI 会话管理

## 证据(README 行号)

> L3: **Find and resume any Claude Code session, from any project.**
> L47: - **Stays on your machine.** `ccs` reads the files Claude Code keeps in `~/.claude` and writes there only when you
> L59: `ccs stat` reads the same transcripts as `ccs` and shows, on a board in your browser, how you use Claude Code over

## 星数曲线

```mermaid
xychart-beta
    title "linnykoleh/claude-code-sessions 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-22"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-18 5 → 2026-12-22 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `49e34b5edf62` · [字段定义](../../DATASET.md)*
