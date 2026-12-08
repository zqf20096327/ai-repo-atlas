# tickernelz/opencode-mem

⭐ 1,924 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/tickernelz/opencode-mem) · [官网](https://opencode-mem.zhafron.my.id) · 个人维护

**为 OpenCode 编码 agent 提供跨会话持久记忆的插件**

以 OpenCode 插件形式安装（npm 包或本地源码检出），用内嵌 Turso/libSQL 向量数据库存储项目记忆。会话空闲时通过后台 AI 请求自动抽取记忆，检索后注入模型上下文，并跨项目学习用户偏好画像。支持 12+ 本地 CPU 嵌入模型或任意 OpenAI 兼容嵌入 API，配备 Web UI、凭据脱敏、Markdown 导出与导入。自动捕获要求能返回结构化/工具调用的 provider；musl Linux 与 Intel Mac 无本地数据库绑定。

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

- 内嵌 Turso/libSQL 向量库，无需独立向量数据库服务
- 会话空闲后台 AI 请求自动抽取记忆并注入模型上下文
- 捕获前凭据脱敏（API key、PEM 私钥、<private> 标签）
- 12+ 本地 CPU 嵌入模型或 OpenAI 兼容嵌入 API，无需 GPU

## 适用场景

- 让 OpenCode 编码 agent 记住项目技术决策并在下次会话复用
- 跨项目沉淀个人编码偏好与工作流画像
- 在本地离线保存记忆并防止凭据写入记忆库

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
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1831 --> 1931
    line [1839, 1849, 1856, 1857, 1858, 1860, 1863, 1869, 1871, 1876, 1880, 1879, 1883, 1884, 1885, 1888, 1895, 1897, 1898, 1902, 1905, 1909, 1920, 1921, 1923, 1923]
```

2026-11-08 1,839 → 2026-12-08 1,923（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `614e3b09c9e8` · [字段定义](../../DATASET.md)*
