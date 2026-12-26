# tickernelz/opencode-mem

⭐ 1,975 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/tickernelz/opencode-mem) · [官网](https://opencode-mem.zhafron.my.id) · 个人维护

**为 OpenCode 编码 agent 提供本地向量库持久记忆的插件**

一个 OpenCode 插件，通过内嵌 Turso 数据库（F32_BLOB 向量、精确余弦搜索）为 AI 编码 agent 提供跨会话的持久记忆：会话空闲时由后台 AI 请求自动抽取项目记忆，并在后续对话中将相关记忆与用户画像注入模型上下文。支持多 provider 摘要、12+ 本地 CPU 嵌入模型或 OpenAI 兼容嵌入 API、Web UI、凭据脱敏、Markdown 导出与 Git 同步备份。限制：musl Linux 与 Intel Mac 无原生绑定，旧 libSQL/DiskANN 索引需手动迁移。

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

- 内嵌 Turso 向量数据库，无需独立向量库或自编译 SQLite
- 会话空闲时自动抽取记忆并注入后续模型上下文
- 12+ 本地 CPU 嵌入模型（无 GPU 要求）或 OpenAI 兼容嵌入 API
- 捕获前凭据脱敏与 <private> 标签保护，支持导出/导入/Git 同步

## 适用场景

- 让 OpenCode 编码 agent 在多次会话间保留项目上下文
- 学习用户偏好与工作流形成跨项目用户画像
- 在本地离线环境下运行 agent 记忆而不依赖远程服务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: A persistent memory system for AI coding agents that enables long-term context retention across sessions using loca
> L23: - **Multi-provider AI support:** any provider configured in OpenCode (`opencodeProvider` / `opencodeModel`), or a m
> L116: For OpenCode v2, add the package to the native `plugins` list:

## 星数曲线

```mermaid
xychart-beta
    title "tickernelz/opencode-mem 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1887 --> 1983
    line [1895, 1897, 1898, 1902, 1905, 1909, 1920, 1921, 1923, 1924, 1930, 1931, 1936, 1937, 1941, 1944, 1945, 1948, 1950, 1952, 1956, 1961, 1967, 1970, 1972, 1975]
```

2026-11-27 1,895 → 2026-12-26 1,975（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f08cff0e38ff` · [字段定义](../../DATASET.md)*
