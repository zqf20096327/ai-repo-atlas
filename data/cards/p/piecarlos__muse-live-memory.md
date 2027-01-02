# piecarlos/muse-live-memory

⭐ 4 · Python · 推送 2026-12-30 · [GitHub](https://github.com/piecarlos/muse-live-memory) · 个人维护 · 中文 README

**Muse 助手的本地记忆库：SQLite 存储、单行索引与语义检索**

为 Muse 个人助手提供记忆管理的扩展包：将只增不减的 MEMORY.md 文本迁移为本地 SQLite 数据库，MEMORY.md 精简为单行索引，事实更新时旧版本即时移出索引并保留历史。检索含关键词与语义两种模式，语义模型在本机运行、无网络与 API 调用，约 3 秒/次，作为关键词失败时的回退。作者以 10 条口语化查询实测检索命中率，并说明剩余遗忘源于 agent 行为而非工具。一条 Python 命令完成安装、备份与迁移，原文件保留可回滚。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记忆迁移为本地 SQLite 数据库，MEMORY.md 变为单行精简索引
- 事实更新即时替换旧版本，避免新旧事实同时进入上下文
- 关键词+语义双模式检索，语义模型本地运行、无网络无 API
- 安装器自动备份原 MEMORY.md，可复制备份回滚

## 适用场景

- 让 Muse 助手记住的事实不再新旧冲突、过时信息堆积
- 本地离线管理个人助手的长长期记忆数据
- 用口语化描述（如「vault 那件事」）检索记忆条目

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L61: - The detail leaves the text file and lives in a **real SQLite database**, a
> L67: - Search has two modes: **by keyword**, instant, and **by meaning**, which
> L74: One command (`python3 instalar.py`), no manual steps:

## 星数曲线

```mermaid
xychart-beta
    title "piecarlos/muse-live-memory 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `65e6aa20cf44` · [字段定义](../../DATASET.md)*
