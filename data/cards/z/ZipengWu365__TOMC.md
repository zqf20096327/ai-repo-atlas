# ZipengWu365/TOMC

⭐ 265 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ZipengWu365/TOMC) · [官网](https://github.com/ZipengWu365/TOMC) · 个人维护 · 中文 README

**为 Codex/Claude Code 等 MCP 客户端提供上下文压缩与任务记忆**

以 MCP server 形式运行的记忆与上下文压缩工具：对用户提交的历史与笔记做任务导向的记忆编译，保留事实的最新值并附来源行，改动值标注 STATE? 供人工核验；提供 prepare_context、remember_memory、recall_memory 等接口，笔记存于本地 sqlite。安装路径覆盖 Claude Code 插件市场、Codex 安装脚本、任意 MCP 客户端源码安装与 Python API。限制：不缩小客户端已管理的当前对话，约 10K token 以下短历史收益有限，且依赖词面匹配而非语义匹配。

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

- 记忆编译保留事实最新值并附带来源行
- 提供 prepare_context / recall_memory 的 Python API 与 MCP server 两种接入方式
- 支持 Claude Code 插件市场、Codex 安装器与通用 MCP 客户端源码部署
- 本地存储与擦除机制（tomc erase-all / forget_memory）

## 适用场景

- 跨会话向编程助手携带项目决策的最新状态，避免重复解释
- 长对话历史在预算内压缩后送入模型以减少请求输入
- 在不同 MCP 客户端之间迁移并保留已保存的笔记

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: ZipengWu365/TOMC MCP server
> L13: **After installing, say to your assistant: "Try TOMC Memory".** In a terminal: `tomc try`.
> L54: ### Any MCP client (Cursor, Claude Desktop, WorkBuddy, TRAE …)

## 星数曲线

```mermaid
xychart-beta
    title "ZipengWu365/TOMC 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-05", "2026-12-27"]
    y-axis "stars" 263 --> 266
    line [264, 265, 265]
```

2026-11-28 264 → 2026-12-27 265（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6fa43717d748` · [字段定义](../../DATASET.md)*
