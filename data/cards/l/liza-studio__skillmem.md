# liza-studio/skillmem

⭐ 16 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/liza-studio/skillmem) · [官网](https://skillmem.dev) · 个人维护

**为编码 agent 提供本地持久化的技能记忆层**

为 Claude Code 与 Codex CLI 提供本地 SQLite 技能与记忆层：任务后把执行过程记录为 skill，下次任务前召回；技能强度由通过测试的证据提升（经 MCP 时自述不算），闲置按艾宾浩斯曲线衰减并归档。每条记忆带来源标注（owner/agent/imported/derived），仅 owner 可批准为规则，未批准内容以数据块注入。FTS5 BM25 + 本地 ONNX 嵌入实现离线双语混合检索。读写不调 LLM、无 API key；session-recap 钩子是唯一例外，会经 claude CLI 外发文本。提供 MCP 工具与六种 agent 的 init 集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 经 MCP 时强度只由被见证的测试通过提升，自述不计
- SHA256 哈希链记录历史，verify 可检出篡改行
- FTS5 BM25 + 本地 ONNX 嵌入的跨语言混合检索（CPU 离线）
- 一条数据库供多个 agent 共享并记录作者

## 适用场景

- 让 Claude Code 会话间保留并复用执行经验
- 希望记忆数据完全留在本地磁盘、无云依赖
- 给 agent 学习的规则做来源审批与信任控制

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: skillmem gives Claude Code and the Codex CLI a local, persistent skill & memory layer. After every non-trivial task
> L31: Agents repeat their mistakes because each session starts from zero. Existing "memory" tools store facts; skillmem s
> L67: |**Where it runs**|your disk. SQLite + FTS5 + a local ONNX embedding model. No API key, no cloud, no Docker, no gra

## 星数曲线

```mermaid
xychart-beta
    title "liza-studio/skillmem 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-12", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 12 --> 17
    line [13, 14, 15, 16, 16]
```

2026-12-02 13 → 2026-12-31 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `175e36b99966` · [字段定义](../../DATASET.md)*
