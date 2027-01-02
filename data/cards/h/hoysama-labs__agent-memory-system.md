# hoysama-labs/agent-memory-system

⭐ 3 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/hoysama-labs/agent-memory-system) · 组织维护 · 中文 README

**AI agent 的本地优先记忆系统：事实存库，MEMORY.md 做轻量路由**

为 AI agent 设计的记忆管理方案：持久事实存入本地 SQLite 数据库，MEMORY.md 压缩为小于 4KB 的路由与常驻规则文件，每轮注入以降低 token 消耗。通过 wrapper CLI 提供 recall/remember/revise/forget 等命令；每次写入触发事件驱动维护（去重、事实拆分、语义取代守卫、取消/复活扫描）；检索支持阿拉伯语归一化、trigram 搜索与阿英查询扩展。核心存储零运行时依赖，仅本地运行，需 Python ≥ 3.11，安装方式为复制目录并配置环境变量。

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

- 事实存 SQLite，MEMORY.md 保持 <4KB 路由文件
- 事件驱动维护：去重、语义取代守卫、取消/复活扫描
- 阿拉伯语感知检索（归一化、trigram、阿英查询扩展）
- 核心存储 SQLite WAL + FTS5，零运行时依赖，仅本地

## 适用场景

- 为长期运行的 AI agent 管理可溯源的事实记忆
- 解决 MEMORY.md 不断膨胀导致的 token 开销与规则混杂问题
- 需要阿拉伯语内容检索的 agent 记忆场景

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: A local-first memory system for AI agents: durable facts live in a SQLite
> L26: - `intelligent_memory/SKILL.md` — the agent skill: when to recall, how to write.
> L27: - `intelligent_memory/scripts/memory.py` — the wrapper CLI:

## 星数曲线

```mermaid
xychart-beta
    title "hoysama-labs/agent-memory-system 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `89869f48d15c` · [字段定义](../../DATASET.md)*
