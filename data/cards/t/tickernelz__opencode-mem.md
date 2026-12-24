# tickernelz/opencode-mem

⭐ 1,972 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/tickernelz/opencode-mem) · [官网](https://opencode-mem.zhafron.my.id) · 个人维护

**给 OpenCode 编码代理加跨会话持久记忆的插件**

基于内嵌 Turso 向量数据库的 OpenCode 插件，把会话中的技术工作经后台 AI 请求提取为项目记忆，并在后续会话按相关性注入模型上下文，同时维护跨项目用户画像。本地嵌入模型经 CPU（ONNX）运行，无需 GPU；支持多 provider 与 OpenAI 兼容嵌入 API。提供 Web UI、凭据脱敏、导出/导入与 Git 备份同步。musl Linux 与 Intel Mac 缺少数据库绑定，旧 SQLite 分片需手动迁移。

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

- 内嵌 Turso 向量检索，无需独立向量数据库
- 会话空闲时后台提取记忆并自动注入上下文
- 凭据脱敏、<private> 标签与可选静态加密
- 12+ 本地 CPU 嵌入模型或 OpenAI 兼容嵌入 API

## 适用场景

- 让 OpenCode 编码代理在多次会话间记住项目决策与偏好
- 本地保存代理记忆且不依赖云端向量库
- 多设备间通过 Git 同步代理记忆库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: A persistent memory system for AI coding agents that enables long-term context retention across sessions using loca
> L19: - **Intelligent prompt-based memory extraction (auto-capture):** when a session goes idle, a background AI request 
> L23: - **Multi-provider AI support:** any provider configured in OpenCode (`opencodeProvider` / `opencodeModel`), or a m

## 星数曲线

```mermaid
xychart-beta
    title "tickernelz/opencode-mem 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1877 --> 1978
    line [1885, 1888, 1895, 1897, 1898, 1902, 1905, 1909, 1920, 1921, 1923, 1924, 1930, 1931, 1936, 1937, 1941, 1944, 1945, 1948, 1950, 1952, 1956, 1961, 1967, 1970]
```

2026-11-25 1,885 → 2026-12-24 1,970（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `077662c8d9d9` · [字段定义](../../DATASET.md)*
