# AgentToolkit/altk-evolve

⭐ 146 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/AgentToolkit/altk-evolve) · [官网](https://agenttoolkit.github.io/altk-evolve/) · 组织维护

**让 AI agent 从历史轨迹学习经验准则的内存层**

Evolve 将 agent 过往执行轨迹转化为可复用的指导准则（guidelines），供后续任务检索注入，不修改模型权重。提供两个形态：Lite 版嵌入 Claude Code、Codex 等现有 agent 助手；完整版通过 MCP server 提供工具集成，支持向量存储记忆、LLM 冲突消解、准则合并与聚类。后端可选文件系统（默认文本匹配）或 pgvector/Milvus 向量检索，嵌入默认 FastEmbed。README 给出 AppWorld、τ²-bench 基准数字。API 无鉴权，定位为本地运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从轨迹生成可复用 guidelines，含来源溯源与支持计数
- MCP server 提供 17+ 工具（检索、保存轨迹、保留策略等）
- 后端可选 filesystem/pgvector/Milvus，嵌入默认 FastEmbed
- Lite 版可直接装入 Claude Code / Codex

## 适用场景

- 让客服类 agent 从历史会话积累可检索的操作准则
- 给 Claude Code 等助手接入任务经验记忆
- 为 agent 记忆配置数据保留策略与合规状态检查

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: Evolve helps AI agents learn from experience. It turns past trajectories into reusable guidelines that help agents 
> L14: The Lite version is designed to effortlessly slot into existing agent assistants like Claude Code and Codex. The fu

## 星数曲线

```mermaid
xychart-beta
    title "AgentToolkit/altk-evolve 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 142 --> 147
    line [143, 144, 145, 146, 145, 146, 146]
```

2026-12-04 143 → 2027-01-02 146（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `862b70c70734` · [字段定义](../../DATASET.md)*
