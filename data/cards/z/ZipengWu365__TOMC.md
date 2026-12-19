# ZipengWu365/TOMC

⭐ 265 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ZipengWu365/TOMC) · [官网](https://github.com/ZipengWu365/TOMC) · 个人维护 · 中文 README

**面向 MCP 客户端的 CPU 上下文压缩与任务记忆工具**

以 MCP server 与 Python 库形式提供，为 Codex、Claude Code、Cursor、TRAE、WorkBuddy 等客户端压缩交接的历史上下文并保存任务笔记：prepare_context 按预算裁剪历史并保留变更事实的最新值，recall_memory 读取本地 SQLite 记忆。需自备历史，不压缩客户端当前会话；短历史收益有限，匹配按词面而非语义，被疑变更的值标注 STATE?。提供 Claude Code 插件、Codex 安装包与源码安装三种路径。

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

- prepare_context 按预算压缩历史，保留变更事实的最新值与出处行
- 任务记忆存储于本地 ~/.tomc/memory.sqlite3，支持 forget_memory 与 erase-all
- 提供 Claude Code 插件市场安装、Codex 安装包与任意 MCP 客户端源码安装
- 离线回归测试与 benchmark 数据附条件说明，支持 make reproduce

## 适用场景

- 切换 AI 编码助手时保留项目决策的最新版本
- 长历史对话交给助手前压缩输入 token
- 跨客户端保存并读取任务笔记

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: ZipengWu365/TOMC MCP server
> L23: 1. **It does not shrink the chat your assistant is already having.** Claude Code and Codex manage their own chat. T

## 星数曲线

```mermaid
xychart-beta
    title "ZipengWu365/TOMC 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-05", "2026-12-19"]
    y-axis "stars" 263 --> 266
    line [264, 265, 265]
```

2026-11-20 264 → 2026-12-19 265（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `34de995a87ac` · [字段定义](../../DATASET.md)*
