# tickernelz/opencode-mem

⭐ 1,967 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/tickernelz/opencode-mem) · [官网](https://opencode-mem.zhafron.my.id) · 组织维护

**OpenCode 插件：为编码 agent 提供本地向量库持久记忆**

面向 OpenCode v2 的插件，为 AI 编码代理提供跨会话的持久记忆：会话空闲时由后台 AI 请求自动提取项目记忆，检索后在模型上下文中注入相关记忆与用户画像。存储使用内嵌 Turso 数据库（F32_BLOB 向量 + 精确余弦搜索），无需独立向量数据库；嵌入默认用 Xenova/nomic-embed-text-v1 在 CPU 本地运行，也可配置 OpenAI 兼容嵌入 API。附带 Web UI（时间线、画像、技能库）、凭据脱敏、导出/导入与 Git 备份同步。注意：musl Linux 与 Intel Mac 无本地数据库绑定；自动捕获需支持结构化输出的 provider。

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

- 内嵌 Turso 向量搜索，无需独立向量数据库
- 会话空闲时后台 AI 自动捕获记忆并注入召回上下文
- 12+ 本地 CPU 嵌入模型，无需 GPU
- 凭据脱敏、<private> 标签、可选静态加密与 Git 备份同步

## 适用场景

- 让 OpenCode 编码代理在多次会话间保留项目上下文
- 跨项目学习个人编码偏好与工作流
- 本地化存储记忆以满足隐私要求

## 场景标签

`Agent 记忆` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L14: A persistent memory system for AI coding agents that enables long-term context retention across sessions using loca
> L23: - **Multi-provider AI support:** any provider configured in OpenCode (`opencodeProvider` / `opencodeModel`), or a m

## 星数曲线

```mermaid
xychart-beta
    title "tickernelz/opencode-mem 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1876 --> 1975
    line [1884, 1885, 1888, 1895, 1897, 1898, 1902, 1905, 1909, 1920, 1921, 1923, 1924, 1930, 1931, 1936, 1937, 1941, 1944, 1945, 1948, 1950, 1952, 1956, 1961, 1967]
```

2026-11-24 1,884 → 2026-12-23 1,967（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `489d4813e577` · [字段定义](../../DATASET.md)*
