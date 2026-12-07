# ZipengWu365/TOMC

⭐ 265 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/ZipengWu365/TOMC) · [官网](https://github.com/ZipengWu365/TOMC) · 个人维护 · 中文 README

**为 MCP 客户端提供 CPU 端上下文压缩与任务记忆**

以 MCP server 形式提供的上下文压缩与任务记忆工具：对用户提交的历史对话按预算保留最新事实值（如框架从 Flask 多次迁移后仅返回最新值及出处行），并支持保存/召回个人笔记与离线自检。官方给出 Claude Code 插件与 Codex 安装包安装路径，其他 MCP 客户端经源码安装后用 setup 命令写入配置；作者声明未缩小助手当前聊天、短历史收益有限、匹配基于词面而非语义，且部分客户端未经验证。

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

- prepare_context 压缩历史并保留变更事实的最新值与出处行
- 以 MCP server 接入 Claude Code、Codex、Cursor、TRAE、WorkBuddy 等客户端
- 离线自检（144 题、无模型调用）与 make reproduce 可复现路径
- 笔记本地存储于 ~/.tomc/memory.sqlite3，支持按条或全部擦除

## 适用场景

- 长项目对话换新会话时让助手直接拿到最新决策而非旧版本
- 为长历史上下文按预算压缩以减少请求输入
- 在 Codex 与 Claude Code 之间迁移并保留已保存笔记

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: ZipengWu365/TOMC MCP server
> L23: 1. **It does not shrink the chat your assistant is already having.** Claude Code and Codex manage their own chat. T
> L30: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "ZipengWu365/TOMC 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-05", "2026-12-07"]
    y-axis "stars" 198 --> 271
    line [204, 264, 265, 265]
```

2026-11-07 204 → 2026-12-07 265（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e91b0892f600` · [字段定义](../../DATASET.md)*
