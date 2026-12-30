# jkitchin/crucible

⭐ 16 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/jkitchin/crucible) · [官网](http://kitchingroup.cheme.cmu.edu/crucible/) · 个人维护

**把论文与数据经 LLM 编译成可检索 org-mode 知识库**

Crucible 是一个个人知识库系统：将论文、notebook、实验数据等一手资料摄取后由 LLM 蒸馏为相互链接的 org-mode wiki，并用 SQLite 图数据库追踪来源、文章、概念与链接关系。检索采用 FTS5 关键词与 ollama 向量嵌入的混合方式，经倒数秩融合合并。用户主要通过 Claude Code 与知识库对话，由 agent 读写和维护 wiki；提供 Python CLI，支持 merge/clone/pull、MCP 服务及 HTML 发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 蒸馏一手资料为 org-mode wiki，附带 SQLite 图数据库结构化查询
- FTS5 关键词 + ollama 嵌入的混合检索，倒数秩融合排序
- 提供 Agent Skills 规范的 crucible skill，可装进 Claude Code 等多个 agent
- 支持跨 crucible 的 merge/clone/pull、全局注册表与 MCP 服务

## 适用场景

- 为基金申请书或综述批量摄取论文并生成跨文献比较文章
- 把实验记录沉淀为随时间积累、可追溯推导链的知识库
- 研究组成员各自维护实例并由 PI 汇总交叉查看

## 场景标签

`科研工具` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L13: Crucible is a personal knowledge base system where primary sources (papers,
> L34: - *Hybrid search*: combines FTS5 keyword search with ollama vector embeddings
> L202: Crucible is designed to be used through [[https://claude.com/claude-code][Claude Code]]. After

## 星数曲线

```mermaid
xychart-beta
    title "jkitchin/crucible 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-24", "2026-12-30"]
    y-axis "stars" 11 --> 17
    line [12, 13, 14, 15, 16, 16]
```

2026-12-01 12 → 2026-12-30 16（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7451f98f87df` · [字段定义](../../DATASET.md)*
