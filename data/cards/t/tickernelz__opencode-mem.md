# tickernelz/opencode-mem

⭐ 1,902 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/tickernelz/opencode-mem) · [官网](https://opencode-mem.zhafron.my.id) · 个人维护

**给 OpenCode 编码代理加跨会话持久记忆的插件**

OpenCode 插件，用内嵌 Turso/libSQL 向量数据库为 AI 编码代理提供跨会话的持久记忆：会话空闲时由后台 AI 请求自动抽取项目记忆，检索后注入模型上下文，并学习跨项目的用户偏好档案。提供 12+ 本地 CPU 嵌入模型或 OpenAI 兼容嵌入 API、Web UI、凭证脱敏（对识别格式的凭据 best-effort）、Markdown vault 导出导入与分片迁移。经 CI 测试的平台为 Ubuntu、Windows、macOS 15+/Apple Silicon；musl Linux 与 Intel Mac 无本地数据库绑定。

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
- 会话空闲时后台自动抽取记忆并注入上下文（chatMessage）
- 12+ 本地 CPU 嵌入模型或 OpenAI 兼容嵌入 API
- 捕获前凭证脱敏与 <private> 标签保护

## 适用场景

- 让 OpenCode 编码代理在多次会话间保留项目上下文
- 学习并跨项目复用个人编码偏好与工作流
- 本地存储记忆数据以控制敏感信息外流

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: A persistent memory system for AI coding agents that enables long-term context retention across sessions using loca
> L18: - **Local database:** embedded Turso/libSQL with native vector search, stored under `storagePath`. No separate vect
> L23: - **Multi-provider AI support:** any provider configured in OpenCode (`opencodeProvider` / `opencodeModel`), or a m

## 星数曲线

```mermaid
xychart-beta
    title "tickernelz/opencode-mem 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 1769 --> 1914
    line [1786, 1792, 1797, 1800, 1807, 1810, 1781, 1839, 1849, 1856, 1857, 1858, 1860, 1863, 1869, 1871, 1876, 1880, 1879, 1883, 1884, 1885, 1888, 1895, 1897, 1898, 1902]
```

2026-10-28 1,786 → 2026-11-30 1,902（+116）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `f9750e34b49e` · [字段定义](../../DATASET.md)*
