# tickernelz/opencode-mem

⭐ 1,983 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/tickernelz/opencode-mem) · [官网](https://opencode-mem.zhafron.my.id) · 个人维护

**为 OpenCode 编码 agent 提供跨会话持久记忆的插件**

OpenCode v2 的插件：会话空闲时由后台 AI 请求提取技术工作为项目记忆，检索到的记忆与用户画像注入模型上下文，实现跨会话长期上下文留存。存储用内嵌 Turso 数据库的 F32_BLOB 向量做精确余弦检索，本地嵌入模型走 CPU 无需 GPU，也支持 OpenAI 兼容嵌入 API。附记忆去重、凭据脱敏、Markdown 导出、JSON 备份/Git 同步与 Web UI。通过 OpenCode plugins 列表安装，运行依赖 Bun 环境。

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

- 内嵌 Turso 数据库原生向量检索，无需独立向量库
- 会话空闲时自动提取记忆，并按相关性注入模型上下文
- 捕获前凭据脱敏（GitHub token、AWS key、PEM 私钥等格式）
- 12+ 本地 CPU 嵌入模型，无需 GPU

## 适用场景

- 让 OpenCode 编码 agent 记住项目偏好与工作模式，跨会话延续上下文
- 在无 GPU 的本地机器上运行带向量检索的 agent 记忆系统
- 通过 Git 仓库在多台设备间同步 agent 记忆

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
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 1894 --> 1991
    line [1902, 1905, 1909, 1920, 1921, 1923, 1924, 1930, 1931, 1936, 1937, 1941, 1944, 1945, 1948, 1950, 1952, 1956, 1961, 1967, 1970, 1972, 1975, 1979, 1983, 1983]
```

2026-11-30 1,902 → 2026-12-29 1,983（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `819500b0f084` · [字段定义](../../DATASET.md)*
