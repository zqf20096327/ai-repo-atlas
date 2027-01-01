# ZipengWu365/TOMC

⭐ 265 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ZipengWu365/TOMC) · [官网](https://github.com/ZipengWu365/TOMC) · 个人维护 · 中文 README

**为 Codex/Claude Code 等 MCP 客户端提供上下文压缩与任务记忆**

以 MCP server 形式运行的 Python 工具，对手动交给它的历史对话与已保存笔记做基于词面匹配的压缩（prepare_context），并维护本地 SQLite 任务记忆（remember/forget_memory），使新会话能取回变更事实的最新值与出处行。限制：不缩短客户端自身管理的聊天，短历史收益小，改写措辞可能漏检，部分客户端安装未经实机验证，论文尚未公开。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 压缩后上下文保留变更事实的最新值及其出处行，含 STATE? 疑似冲突标记
- 任务记忆存于本地 ~/.tomc/memory.sqlite3，支持按 notebook 删除或全部清除
- 提供 Claude Code 插件市场安装、Codex 安装脚本与任意 MCP 客户端的 git clone 安装路径
- 离线基准含 144 题最新值检查与 make reproduce 复现入口

## 适用场景

- 跨会话向编程助手传递项目决策的最新状态
- 压缩长项目聊天历史以减少发给模型的输入
- 在 Codex 与 Claude Code 之间迁移并保留已存笔记

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: ZipengWu365/TOMC MCP server
> L23: 1. **It does not shrink the chat your assistant is already having.** Claude Code and Codex manage their own chat. T
> L26: 4. **What gets stored, and how to erase it.** Results of `prepare_context` and `recall_memory` are not saved unless

## 星数曲线

```mermaid
xychart-beta
    title "ZipengWu365/TOMC 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-05", "2027-01-01"]
    y-axis "stars" 263 --> 266
    line [264, 265, 265]
```

2026-12-03 264 → 2027-01-01 265（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `9c64fa10ba31` · [字段定义](../../DATASET.md)*
