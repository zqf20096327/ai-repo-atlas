# azzammohammadalazzam4-maker/MI-Memory

⭐ 4 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/azzammohammadalazzam4-maker/MI-Memory) · 个人维护

**给 AI 编码代理提供本地持久化共享记忆的存储引擎**

本地优先的记忆层：用 SQLite 存储结构化记忆（架构、决策、经验、约定、知识），通过混合检索打分返回命中依据与出处，并提供 REST API、Python SDK、CLI 和 MCP server 四种同一存储的访问方式。写入时做内容哈希+Jaccard+嵌入余弦的去重与矛盾链接（以 supersede 取代删除），带置信度、验证状态与复审策略等质量字段。完全离线运行，无需云账号或 AI API；默认嵌入为确定性哈希，需训练模型时配置 openai。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- REST API / Python SDK / CLI / MCP server 四通道共用同一 SQLite 记忆库
- 写入时去重（哈希+Jaccard+余弦，阈值 0.82）与矛盾配对、supersede 机制
- 检索打分五分量（相关性/重要性/置信度/时效/使用）逐项返回可审计
- 完全离线运行，未验证的 agent 输出一律存为 proposed 状态

## 适用场景

- 让多个 AI 编码代理跨会话共享项目架构与决策记忆
- 记录踩坑经验并复用已验证的解决方案
- 为 agent 记忆做备份、导入导出与过期归档管理

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: - Serves the same store through REST, Python SDK, CLI and an MCP server for AI coding agents.
> L18: - Runs fully offline: local SQLite, local embeddings, no account and no mandatory AI API.

## 星数曲线

```mermaid
xychart-beta
    title "azzammohammadalazzam4-maker/MI-Memory 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-10 4 → 2026-12-12 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `bc745c27719c` · [字段定义](../../DATASET.md)*
