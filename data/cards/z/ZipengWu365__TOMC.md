# ZipengWu365/TOMC

⭐ 265 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ZipengWu365/TOMC) · [官网](https://github.com/ZipengWu365/TOMC) · 个人维护 · 中文 README

**为 AI 编码助手提供上下文压缩与任务记忆的 MCP 服务器**

以 MCP 服务器形式运行的 Python 工具：对手动提供的历史与保存的笔记做任务导向记忆编译，事实变更时只返回最新值及其出处行。通过插件接入 Claude Code 与 Codex，经源码接入 Cursor、TRAE、WorkBuddy 等 MCP 客户端；Python API 可在调用前压缩历史消息。限制：不压缩助手自身当前会话、约 10K token 以下收益小、按词匹配可能漏改写更新，部分客户端配置未经真机验证。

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

- 事实变更时输出最新值并附带出处行，歧义值标记 STATE? 待核查
- 默认预算下 144 道离线检查题全部返回最新值，无需模型调用
- 提供 Claude Code/Codex 插件与通用 MCP 客户端源码接入两条路径
- 记忆存储于本地 ~/.tomc/memory.sqlite3，提供 forget_memory 与 tomc erase-all 删除手段

## 适用场景

- 在多个 AI 编码助手间切换时保留并迁移任务记忆
- 向助手提供长项目历史时压缩输入且保留最新决策
- 本地保存项目事实笔记供后续会话召回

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `7746b926538d` · [字段定义](../../DATASET.md)*
