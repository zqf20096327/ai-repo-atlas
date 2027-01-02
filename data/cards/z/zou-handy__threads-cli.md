# zou-handy/threads-cli

⭐ 8 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/zou-handy/threads-cli) · 个人维护 · 中文 README

**只读 Meta Threads 命令行工具：为人类与 AI agent 读取并归档公开内容**

终端优先的 Meta Threads 只读 CLI 与 Python 库：默认零登录匿名读取公开主页、帖子、回复、转发与搜索；可选复用本地登录态导出个人收藏/点赞；支持完全离线导入 Meta 官方数据导出包，存入 SQLite FTS5 归档库实现毫秒级中英文检索；附带零后端静态网页版离线搜索。面向人类用户与 Claude Code、Cursor 等 AI agent 提供统一 JSON/YAML 机读输出信封。限制：严格只读，无任何写操作，遇风控即熔断。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认零登录匿名读取公开内容（SSR + 公开 Relay 查询）
- 离线导入 Meta 官方数据导出包并修复 UTF-8 双编码乱码
- SQLite FTS5 trigram 混合检索，本地毫秒级离线搜索
- Agent 友好机读契约：统一信封、非 TTY 自动 YAML、compact 裁剪

## 适用场景

- 无登录态读取 Threads 公开主页与帖子
- 离线备份并全文检索个人收藏与点赞
- 让 AI agent 通过结构化输出读取 Threads 数据
- 手机浏览器离线搜索导出的 Threads 数据

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L8: A read-only, terminal-first Meta Threads CLI and Python library for humans and AI agents (Claude Code, Cursor, Antig
> L24: - **Agent-First Structured Output**: Unified `{ok, schema_version: "1", data, pagination?, error?}` envelope (SCHEM
> L128: - **Agent 友好机读契约**：统一 `{ok, schema_version: "1", data, pagination?, error?}` 信封（见 SCHEMA.md），非 TTY 自动 YAML，支持 `-c/

## 星数曲线

```mermaid
xychart-beta
    title "zou-handy/threads-cli 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-15", "2026-12-28", "2027-01-02"]
    y-axis "stars" 5 --> 9
    line [6, 7, 8, 8]
```

2026-12-12 6 → 2027-01-02 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `bb337e87fa58` · [字段定义](../../DATASET.md)*
