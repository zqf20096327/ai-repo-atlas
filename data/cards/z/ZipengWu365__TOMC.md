# ZipengWu365/TOMC

⭐ 265 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ZipengWu365/TOMC) · [官网](https://github.com/ZipengWu365/TOMC) · 个人维护 · 中文 README

**给 AI 编码助手提供上下文压缩与任务记忆的 MCP 服务器**

以 MCP 服务器形式接入 Codex、Claude Code、Cursor 等客户端：对手动提供的历史与保存的笔记做面向任务的上下文压缩，当同一事实多次变更时仅返回最新值及其出处行；笔记以 SQLite 存于本机。提供 Python API（prepare_context）、tomc CLI 与离线自检。限制：不压缩客户端当前会话，约 10K token 以下收益有限，匹配基于词面而非语义，Cursor/TRAE/WorkBuddy 等客户端未做真机验证，基准论文尚未公开。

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

- 事实变更时只返回最新值并附出处行，存疑值标记 STATE?
- 通过 Claude Code 插件市场、Codex 安装包与通用 MCP 源码安装三种路径接入
- prepare_context 纯本地运行、无依赖，离线示例可用 tomc try 查看
- 笔记存于本机 ~/.tomc/memory.sqlite3，可单删或一键清除

## 适用场景

- 切换到新会话时不再重复向 AI 解释项目背景与决策
- 长期项目聊天历史超过 10K token 时压缩请求输入
- 在 Codex 与 Claude Code 之间迁移任务笔记

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: ZipengWu365/TOMC MCP server
> L23: 1. **It does not shrink the chat your assistant is already having.** Claude Code and Codex manage their own chat. T
> L54: ### Any MCP client (Cursor, Claude Desktop, WorkBuddy, TRAE …)

## 星数曲线

```mermaid
xychart-beta
    title "ZipengWu365/TOMC 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2027-01-02"]
    y-axis "stars" 263 --> 266
    line [264, 265, 265]
```

2026-12-04 264 → 2027-01-02 265（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `87509ca47ced` · [字段定义](../../DATASET.md)*
