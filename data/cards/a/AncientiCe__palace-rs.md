# AncientiCe/palace-rs

⭐ 22 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/AncientiCe/palace-rs) · [官网](https://palacememory.com/) · 个人维护

**给编程 Agent 的本地记忆 MCP 服务器，单 SQLite 文件本地嵌入**

面向 Claude Code、Codex、Cursor 等编程 Agent 的本地记忆层：以 MCP 服务器与 CLI 形式提供，逐字存储决策、命令、修复与偏好，按 wing/room/drawer 组织，含知识图谱与 Agent 日志。检索用 BM25 与本地嵌入余弦相似度融合，嵌入由 ONNX Runtime 在 CPU 上运行，默认 all-MiniLM-L6-v2，可选多模型并通过校验式迁移切换。单二进制 + 单 SQLite 文件，无 API key、无云依赖；Linux 需 glibc 2.39+，macOS Intel 不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器 + hooks 自动注入相关记忆，无需 Agent 主动搜索
- BM25 与本地嵌入混合检索，结果带来源引用（wing/room/文件/drawer id/分数）
- 多本地嵌入模型可选与带验证的迁移/回滚命令
- 单二进制与单 SQLite 文件，嵌入在 CPU 本地运行，数据不出本机

## 适用场景

- 让编程 Agent 跨会话记住项目决策与已否决的方案
- 团队多个 Agent（Claude Code、Codex、Cursor）共享同一份项目记忆
- 在无云、无 API key 的环境下为 Agent 提供长期记忆
- 用 creative/personal 配置管理世界观设定或个人笔记

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L13:  Local-first memory for coding agents.
> L30: Palace gives Claude Code, Codex, Cursor, Gemini CLI, VS Code, OpenCode,
> L65: - **Shipping as one binary.** No Python, no vector database, no Docker. One

## 星数曲线

```mermaid
xychart-beta
    title "AncientiCe/palace-rs 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-25", "2026-12-31", "2027-01-02"]
    y-axis "stars" 13 --> 23
    line [14, 16, 18, 19, 21, 22, 22]
```

2026-12-04 14 → 2027-01-02 22（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4edcd24b6b63` · [字段定义](../../DATASET.md)*
