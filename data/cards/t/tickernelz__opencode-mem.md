# tickernelz/opencode-mem

⭐ 1,990 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/tickernelz/opencode-mem) · [官网](https://opencode-mem.zhafron.my.id) · 个人维护 · 中文 README

**给 OpenCode 编码代理加持久记忆的本地向量库插件**

OpenCode 插件，为编码代理提供跨会话的长期记忆：会话空闲时由后台 AI 请求抽取项目记忆，检索后注入模型上下文，并学习跨项目的用户偏好档案。记忆存储于嵌入式 Turso 数据库，用 F32_BLOB 向量做精确余弦检索，无需独立向量库。支持多 provider 摘要与 12+ 本地 CPU 嵌入模型；提供 Web UI、Markdown 导出、JSON 备份与 Git 同步。限制：Alpine/musl 与 Intel Mac 无本地数据库绑定，凭证脱敏为尽力而为。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 嵌入式 Turso 向量检索，无需独立向量数据库
- 空闲会话自动抽取记忆并注入后续上下文
- 12+ 本地 CPU 嵌入模型，无需 GPU
- 凭证脱敏、<private> 标签与可选静态加密

## 适用场景

- 让编码代理在新会话中记住项目的技术决策
- 跨多个项目积累个人偏好与工作流档案
- 本地隐私环境下保存代理记忆并做备份同步

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: A persistent memory system for AI coding agents that enables long-term context retention across sessions using loca
> L19: - **Intelligent prompt-based memory extraction (auto-capture):** when a session goes idle, a background AI request 
> L20: - **Automatic recall:** relevant memories and the user profile are injected into the model's context (`chatMessage`

## 星数曲线

```mermaid
xychart-beta
    title "tickernelz/opencode-mem 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1897 --> 1999
    line [1905, 1909, 1920, 1921, 1923, 1924, 1930, 1931, 1936, 1937, 1941, 1944, 1945, 1948, 1950, 1952, 1956, 1961, 1967, 1970, 1972, 1975, 1979, 1983, 1991, 1990]
```

2026-12-02 1,905 → 2026-12-31 1,990（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4f5dacd1dd56` · [字段定义](../../DATASET.md)*
