# Armorys/MEIS

⭐ 6 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Armorys/MEIS) · 个人维护 · 中文 README

**给 AI Agent 的本地优先记忆与技能进化层**

MEIS 以 Python 标准库与本地 SQLite 实现的 Agent 配套层，提供带场景/标签/置信度与 FTS5 检索的长期记忆、技能提案的暂存—验证—批准—安装—回滚流程、按使用与改进计数升级的主动学习、犯错手册与复盘台账。所有变更走账本并支持健康检查与来源固定审计；数据不出本地，凭据扫描为正则+熵检测。安装后通过 meis install-host 接入宿主，README 明确不替代宿主原生记忆。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 技能提案流程：暂存→独立验证→批准→原子安装→安全回滚
- 长期记忆含场景/标签/置信度/过期/取代链，FTS5 检索
- 账本哈希链 + meis doctor 完整性检查，可审计可回滚
- 核心仅用 Python 标准库，数据存本地 SQLite

## 适用场景

- 给个人 AI 助手沉淀长期记忆并支持检索
- 对 Agent 安装的技能做审批与回滚管理
- 记录 Agent 犯错并形成修复手册与复盘

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **给 AI Agent 的本地优先进化层 · 长期记忆 / 技能提案 / 主动学习 / 复盘台账**
> L15: > **给 AI agent 的读者说明**：本仓库的主要读者是 AI agent。
> L25: 记忆整理、犯错手册与提案账本合为一体。核心只用 Python 标准库，

## 星数曲线

```mermaid
xychart-beta
    title "Armorys/MEIS 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 4 --> 7
    line [5, 6]
```

2026-12-16 5 → 2026-12-17 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `06f114541bb6` · [字段定义](../../DATASET.md)*
