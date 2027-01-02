# pooyaphoenix/CortexKG

⭐ 29 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/pooyaphoenix/CortexKG) · 个人维护

**为 LLM 对话构建个人知识图谱式长期记忆的应用**

CortexKG 以桌面/Web 应用形式运行，在对话过程中用 LLM 抽取实体与关系，存入带时间戳（created_at/updated_at/mention_count）的知识图谱，并可在后续对话中将图谱注入 system prompt 作为上下文。提供 Memory Control Center 供搜索、编辑、确认/拒绝/删除记忆条目，支持 JSON 导出导入实现记忆跨模型携带，可选用 Neo4j 同步存储，3D 可视化基于 Three.js/WebGL。默认支持本地 JSON 存储与 Ollama 本地推理，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话中抽取实体与关系，构建带时间戳的持久知识图谱
- Memory Control Center：搜索、编辑、确认/拒绝/删除记忆
- JSON 导出导入实现记忆跨模型/跨平台携带
- Neo4j 实时同步与 3D/2D 图谱可视化、时间轴回放

## 适用场景

- 给日常使用的 LLM 助手积累可管理的个人长期记忆
- 切换不同模型/供应商时携带同一份知识图谱
- 以时间轴方式回顾知识的形成过程

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L18: > Transform your conversations into a persistent knowledge graph and give LLMs long-term memory based on **your own
> L33: Instead of repeatedly telling the model who you are, what you know, what you've learned, and how everything is conn
> L46: 5. Future conversations can inject this graph back into the LLM as context.

## 星数曲线

```mermaid
xychart-beta
    title "pooyaphoenix/CortexKG 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-25", "2026-12-30", "2027-01-02"]
    y-axis "stars" 21 --> 30
    line [22, 23, 24, 28, 29, 29]
```

2026-12-04 22 → 2027-01-02 29（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `b5050e56226f` · [字段定义](../../DATASET.md)*
