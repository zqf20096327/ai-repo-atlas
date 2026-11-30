# ahundt/ai-session-search

⭐ 81 · Rust · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/ahundt/ai-session-search) · [官网](https://github.com/ahundt/ai-session-search) · 个人维护

**为 AI 编程 agent 用户索引检索本地会话历史**

基于 Rust 的本地会话检索工具（aise）：从 Claude Code、Claude Desktop、Codex、Cursor、Antigravity、Pi、Google AI Studio、Gemini CLI 等九个 agent 读取本地 transcript，建立可增量刷新的索引，支持字面/正则/模糊搜索、文件版本恢复、会话导出 Markdown、纠错定位与只读 SQL 查询。同一可执行文件提供 CLI、MCP server、Python API 与 Rust 库，安装时自动向检测到的 harness 写入 MCP 配置，支持 macOS/Linux/Windows。仅读取本地文件，不访问云端对话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个索引覆盖九个 agent 提供商，CLI/MCP/Python/Rust 四种入口
- MCP 安装器向各 harness 写入配置，失败自动回滚
- 文件历史提取与会话 Markdown 导出，支持 resume 命令生成
- 词与 trigram 索引加速查询，receipt 可解释查询计划

## 适用场景

- 找回 agent 之前会话里的某次改动或文件版本
- 排查 agent 为何停止、循环或被阻塞
- 在 Claude Code 对话中通过 MCP 查询历史会话

## 场景标签

 · 领域:开发者工具/AI 编程辅助

## 证据(README 行号)

> L3: Search and recover your local AI coding-agent session history from Claude Code, Claude Desktop
> L179: |Provider|Provider ID|Native resume|

## 星数曲线

```mermaid
xychart-beta
    title "ahundt/ai-session-search 星数(近 10 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-30"]
    y-axis "stars" 46 --> 84
    line [49, 50, 51, 49, 52, 66, 74, 79, 81, 81]
```

2026-10-28 49 → 2026-11-30 81（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1656b69fe1e1` · [字段定义](../../DATASET.md)*
