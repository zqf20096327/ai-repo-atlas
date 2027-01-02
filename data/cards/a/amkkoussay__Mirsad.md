# amkkoussay/Mirsad

⭐ 36 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/amkkoussay/Mirsad) · 个人维护

**给多个 AI agent 提供共享记忆的 MCP 服务器**

基于 Model Context Protocol 的共享记忆服务器：多个 agent（Claude、ChatGPT 或任意 MCP 客户端）读写同一个本地 SQLite 文件，存储带双时间轴的事实、含理由与结果的决策单元，冲突进入队列由用户裁决而非机器自动定胜负。写入路径不含 LLM，无需外部服务或 API key，提供本地实时图谱页面查看记忆网络，可导出 Markdown 日志。适合多 agent 协作但缺少共享仓库的场景。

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

- 双时间轴事实：失效不删除，可查询历史真值
- 决策作为一等单元：理由、证据、被否方案、结果可追溯
- 跨 agent 冲突队列：由用户裁决，无静默覆盖
- 写入路径零 LLM，单 SQLite 文件本地运行

## 适用场景

- 多个 agent 在同一项目上工作但无共享仓库时同步记忆
- 记录长期项目中的决策及理由，避免会话间重复决策
- 在本地页面查看 agent 写入的记忆图谱
- 需要事实时间线审计（谁写的、何时为真）的场景

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L58: In technical words: MIRSAD is a **shared memory server for AI agents**,
> L59: built on the Model Context Protocol (MCP) — the standard way AI apps
> L93: - **Zero LLM in the write path** — deterministic storage on a single

## 星数曲线

```mermaid
xychart-beta
    title "amkkoussay/Mirsad 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-25", "2026-12-26", "2026-12-27", "2027-01-02"]
    y-axis "stars" 28 --> 35
    line [29, 32, 33, 34, 34]
```

2026-12-21 29 → 2027-01-02 34（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `dc1732d7a5d7` · [字段定义](../../DATASET.md)*
