# tickernelz/opencode-mem

⭐ 1,952 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/tickernelz/opencode-mem) · [官网](https://opencode-mem.zhafron.my.id) · 个人维护

**为 OpenCode 编码 agent 提供跨会话持久记忆的插件**

以 OpenCode 插件形式安装的持久记忆系统：会话空闲时由后台 AI 请求自动抽取项目记忆（auto-capture），并在每轮请求前将相关记忆与用户画像注入模型上下文（automatic recall）。存储采用内嵌 Turso/libSQL 数据库的 F32_BLOB 向量与精确余弦检索，嵌入默认用 CPU 本地模型（12+ 个 Hugging Face 模型）或 OpenAI 兼容 API。附带 Web UI（时间线、画像、技能库、Markdown vault）、凭据脱敏写入边界、加密选项与导出/导入迁移工具。依赖 Bun 运行时；原生数据库绑定不支持 musl 系 Linux 与 Intel Mac。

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

- 会话空闲时自动抽取记忆并注入模型上下文（chatMessage）
- 内嵌 Turso/libSQL 向量搜索，无需独立向量数据库
- 捕获前移除 GitHub/OpenAI/Anthropic/AWS 等凭据格式，支持 <private> 标签与静态加密
- 本地 CPU 嵌入（0.5–2 GB RAM）或 OpenAI 兼容嵌入 API

## 适用场景

- 让 OpenCode 编码 agent 在多次会话间保留项目上下文
- 跨项目积累个人偏好与工作流画像
- 本地存储代码相关记忆并做凭据脱敏

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: A persistent memory system for AI coding agents that enables long-term context retention across sessions using loca
> L19: - **Intelligent prompt-based memory extraction (auto-capture):** when a session goes idle, a background AI request 
> L112: For OpenCode v2, add the package to the native `plugins` list:

## 星数曲线

```mermaid
xychart-beta
    title "tickernelz/opencode-mem 星数(近 25 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1872 --> 1959
    line [1879, 1883, 1884, 1885, 1888, 1895, 1897, 1898, 1902, 1905, 1909, 1920, 1921, 1923, 1924, 1930, 1931, 1936, 1937, 1941, 1944, 1945, 1948, 1950, 1952]
```

2026-11-21 1,879 → 2026-12-20 1,952（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b16a5842d3ff` · [字段定义](../../DATASET.md)*
