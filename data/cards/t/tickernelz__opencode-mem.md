# tickernelz/opencode-mem

⭐ 1,944 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/tickernelz/opencode-mem) · [官网](https://opencode-mem.zhafron.my.id) · 个人维护

**为 OpenCode 编码 agent 提供本地向量库持久记忆的插件**

OpenCode 插件，通过内嵌 Turso/libSQL 向量数据库为 AI 编码 agent 提供跨会话的持久记忆。会话空闲时由后台 AI 请求自动提取记忆，并在后续请求中将相关记忆与用户画像注入模型上下文；支持去重、可恢复回收站与 consolidation。多 provider 支持（OpenCode 配置或 OpenAI/Anthropic/MiniMax API），嵌入模型 12+ 种本地 CPU 模型或 OpenAI 兼容 API。捕获前对凭据脱敏，支持加密与 Markdown 导出。仅支持特定平台（glibc Linux/Apple Silicon/x64 Windows），不支持 musl 与 Intel Mac。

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

- 内嵌 Turso/libSQL 向量搜索，无需独立向量数据库
- 会话空闲后台 AI 自动捕获记忆并注入上下文
- 12+ 本地 CPU 嵌入模型，无需 GPU
- 凭据脱敏、<private> 标签与可选静态加密

## 适用场景

- 让编码 agent 在多次会话间保留项目上下文
- 跨项目学习用户偏好与工作流模式
- 在隐私敏感环境下本地存储 agent 记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: A persistent memory system for AI coding agents that enables long-term context retention across sessions using loca
> L23: - **Multi-provider AI support:** any provider configured in OpenCode (`opencodeProvider` / `opencodeModel`), or a m
> L62: This plugin uses embedded Turso (`@tursodatabase/database`) with `F32_BLOB` vectors and exact cosine search via `ve

## 星数曲线

```mermaid
xychart-beta
    title "tickernelz/opencode-mem 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1862 --> 1951
    line [1869, 1871, 1876, 1880, 1879, 1883, 1884, 1885, 1888, 1895, 1897, 1898, 1902, 1905, 1909, 1920, 1921, 1923, 1924, 1930, 1931, 1936, 1937, 1941, 1944]
```

2026-11-17 1,869 → 2026-12-16 1,944（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `1387921872f1` · [字段定义](../../DATASET.md)*
