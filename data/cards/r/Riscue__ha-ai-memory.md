# Riscue/ha-ai-memory

⭐ 18 · Python · MIT · 推送 2026-11-11 · [GitHub](https://github.com/Riscue/ha-ai-memory) · 个人维护

**为 Home Assistant Assist 代理提供跨对话长期记忆**

一个 Home Assistant 自定义集成，为 Assist LLM 代理提供持久化长期记忆：事实、偏好、家庭上下文按 Wing→Room 的 Memory Palace 结构存储在本地 SQLite（WAL 模式），检索走向量相似度加关键词回退。三个 LLM 工具（add/search/delete_memory）自动暴露给每个 Assist 代理，另有四个 HA 服务供自动化与脚本调用。记忆分 private/common 作用域与 L0–L3 分层（L0/L1 接线尚未完成，见 Roadmap）。通过 HACS 或手动放置安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个 LLM 工具自动暴露给所有 Assist 代理
- 三种嵌入后端：Ollama 原生 API、OpenAI 兼容端点、零依赖 TF-IDF
- Wing→Room 结构与 private/common 作用域隔离
- SQL 预过滤 + 余弦相似度 + 关键词回退的检索流程

## 适用场景

- 让家庭助手代理记住过敏、偏好等长期信息
- 在自动化脚本中存取与检索记忆条目
- 在仪表盘监控记忆库容量与分层分布

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: A long-term, semantic memory system for Home Assistant's Assist LLM agents. Store facts, preferences,
> L21: - **Native LLM tools**: `add_memory`, `search_memory`, and `delete_memory` are automatically exposed
> L34: - **Three embedding providers**: a native Ollama API, an

## 星数曲线

```mermaid
xychart-beta
    title "Riscue/ha-ai-memory 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-27"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-11-28 16 → 2026-12-27 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `cbd764f04e5a` · [字段定义](../../DATASET.md)*
