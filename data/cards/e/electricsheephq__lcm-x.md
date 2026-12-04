# electricsheephq/lcm-x

⭐ 859 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/electricsheephq/lcm-x) · [官网](https://losslesscontext.com/) · 组织维护

**为 Hermes Agent 提供本地无损记忆的上下文引擎插件**

以 Hermes 插件形式安装的上下文引擎，用 SQLite 存储保留每一轮原始消息，将旧上下文压缩为层级式摘要 DAG，并提供 lcm_recall、lcm_grep 等多个召回工具让 agent 按需检索被压缩的内容，而非依赖一次性摘要。默认本地运行无需 API key；可选接入云嵌入与 Voyage 重排。支持敏感信息脱敏、会话过滤、大负载外置与诊断命令。要求 Hermes ≥ 0.21.3，v0.24.0 起重命名为 hermes-lcm-x/lcm-x，属破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQLite+FTS 本地存储保留原始消息，摘要 DAG 保留来源谱系
- 16 个可声明的 agent 工具用于检索、展开与诊断压缩内容
- 内置 FastEmbed 本地嵌入，可选 Voyage/OpenAI 兼容/Ollama 语义检索
- 敏感模式脱敏、会话 glob 过滤、大负载外置等控制项

## 适用场景

- 长时间使用 Hermes Agent 时保留完整会话历史供检索
- 让 agent 在上下文压缩后仍能找回精确的早期细节
- 通过工具查询会话运行状态与存储健康状况

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Lossless memory for Hermes Agent: every turn kept in a local store, not compacted away, and searchable by your agent
> L80: LCM-X replaces one-shot active-context compression with a SQLite-backed,
> L121: 1. **Persists messages** in a plugin-local SQLite store with FTS metadata.

## 星数曲线

```mermaid
xychart-beta
    title "electricsheephq/lcm-x 星数(近 19 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 49 --> 932
    line [122, 125, 129, 130, 143, 153, 164, 166, 171, 175, 177, 178, 183, 186, 226, 677, 794, 829, 859]
```

2026-11-10 122 → 2026-12-04 859（+737）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `8c4c91869bb3` · [字段定义](../../DATASET.md)*
