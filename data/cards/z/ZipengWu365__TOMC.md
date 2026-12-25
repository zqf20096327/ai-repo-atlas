# ZipengWu365/TOMC

⭐ 265 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ZipengWu365/TOMC) · [官网](https://github.com/ZipengWu365/TOMC) · 个人维护 · 中文 README

**为 MCP 客户端提供 CPU 上下文压缩与任务记忆的服务器**

以 MCP server 形式运行的上下文压缩与任务记忆工具：用户交给它的历史记录与保存的笔记中，压缩后只保留事实的最新版本并附出处行，存储于本地 SQLite。安装路径包括 Claude Code 插件、Codex 插件包、任意 MCP 客户端的源码安装以及 Python API。限制：不缩减客户端自身正在进行的会话，约 10K token 以下历史收益有限，基于词匹配而非语义；Cursor/TRAE/WorkBuddy 等客户端未经真机验证，论文尚未公开。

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

- prepare_context/recall_memory 输出最新值并附来源行，可标注 STATE? 待核对
- 笔记保存在本地 ~/.tomc/memory.sqlite3，提供 forget_memory 与 tomc erase-all
- 离线自测 144 题、BEAM 长历史基准等自报数据，证据账本可离线复现
- 提供桌面伴侣（Windows/macOS）显示上下文缩减估算与周报

## 适用场景

- 让 AI 助手在多次会话间记住项目决策的最新版本
- 压缩长项目历史以减少请求输入 token
- 在 Codex 与 Claude Code 之间切换时保留已保存笔记

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: ZipengWu365/TOMC MCP server
> L23: 1. **It does not shrink the chat your assistant is already having.** Claude Code and Codex manage their own chat. T

## 星数曲线

```mermaid
xychart-beta
    title "ZipengWu365/TOMC 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-05", "2026-12-25"]
    y-axis "stars" 263 --> 266
    line [264, 265, 265]
```

2026-11-26 264 → 2026-12-25 265（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d6b265bb74f7` · [字段定义](../../DATASET.md)*
