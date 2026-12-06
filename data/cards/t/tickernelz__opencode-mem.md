# tickernelz/opencode-mem

⭐ 1,921 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/tickernelz/opencode-mem) · [官网](https://opencode-mem.zhafron.my.id) · 组织维护 · 中文 README

**OpenCode 插件：给编码 agent 提供本地向量库持久记忆**

面向 OpenCode 编码 agent 的持久记忆插件：使用内嵌 Turso/libSQL 数据库与原生向量搜索存储跨会话的项目记忆，无需独立向量数据库。会话空闲时由后台 AI 请求自动抽取记忆，并在每次用户输入时将相关记忆与用户偏好画像注入模型上下文。支持多 provider 摘要模型、12+ 本地 CPU 嵌入模型或 OpenAI 兼容嵌入 API，提供 Web UI、凭据脱敏、加密、导出/导入与 schema 迁移。限制：本地嵌入需约 0.5–2 GB 内存，musl Linux 与 Intel Mac 无本地数据库绑定。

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
- 会话空闲时后台 AI 自动抽取记忆，检索结果注入模型上下文
- 跨项目用户画像学习与去重/合并等记忆维护机制
- 捕获前凭据脱敏与 <private> 标签保护、可选静态加密

## 适用场景

- 让 OpenCode 编码 agent 在多个会话间保留项目上下文
- 积累个人编码偏好与工作流画像供 agent 参考
- 本地存储项目记忆以满足隐私要求

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: A persistent memory system for AI coding agents that enables long-term context retention across sessions using loca
> L18: - **Local database:** embedded Turso/libSQL with native vector search, stored under `storagePath`. No separate vect
> L23: - **Multi-provider AI support:** any provider configured in OpenCode (`opencodeProvider` / `opencodeModel`), or a m

## 星数曲线

```mermaid
xychart-beta
    title "tickernelz/opencode-mem 星数(近 26 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 1767 --> 1935
    line [1781, 1839, 1849, 1856, 1857, 1858, 1860, 1863, 1869, 1871, 1876, 1880, 1879, 1883, 1884, 1885, 1888, 1895, 1897, 1898, 1902, 1905, 1909, 1920, 1921, 1921]
```

2026-11-06 1,781 → 2026-12-06 1,921（+140）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e2320cea7f45` · [字段定义](../../DATASET.md)*
