# yuluod/AllSessions

⭐ 11 · Rust · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/yuluod/AllSessions) · [官网](allsessions.airtools.tools) · 个人维护 · 中文 README

**统一浏览检索本地 AI 编码 Agent 会话记录的桌面工作台**

基于 Tauri 2 与 Rust 的本地桌面应用，将 Codex、Claude Code、Gemini CLI 等约 20 个 AI 编码 Agent 的本地会话文件聚合到一个界面：支持多源浏览与过滤、全文搜索（SQLite 每消息索引、trigram 索引、正则模式）、工具调用与 diff 查看、收藏/标签/备注整理、跨 Agent 项目时间线、token 用量与成本统计、JSON/Markdown 导出。解析、搜索、缓存均在本地完成，不开启本地 HTTP 服务，不含云服务或模型调用。部分来源为只读，个别 Agent 不支持会话恢复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合约 20 个 AI 编码 Agent 的本地会话到一个界面
- 全文搜索：多词匹配、trigram 索引、正则模式、按角色/工具过滤
- token 用量与估算成本统计，支持 CSV/JSON 导出
- Rust 实现解析/搜索/缓存/文件监视，WebView 仅渲染 UI

## 适用场景

- 在多个 AI 编码工具间查找并检索历史会话内容
- 统计各 Agent 的 token 消耗与成本趋势
- 整理收藏、标签化常用会话并导出为 Markdown

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L28: AllSessions is built on Tauri 2. Session discovery, parsing, search, caching, file watching, and maintenance are im
> L96: - Parsing, search, and caching all happen locally
> L24: AllSessions brings local sessions from **Codex, Claude Code, Claude Cowork, Gemini CLI, Grok Build, Pi, Oh My Pi, K

## 星数曲线

```mermaid
xychart-beta
    title "yuluod/AllSessions 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-11"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-03 10 → 2026-12-11 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `b2b0d397e3d2` · [字段定义](../../DATASET.md)*
