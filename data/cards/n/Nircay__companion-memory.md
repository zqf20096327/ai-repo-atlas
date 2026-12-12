# Nircay/companion-memory

⭐ 3 · Python · MIT · 推送 2026-10-27 · [GitHub](https://github.com/Nircay/companion-memory) · 个人维护 · 中文 README

**给陪伴型 AI 提供单文件零依赖的长期记忆库**

单文件 Python 库，用 SQLite 为陪伴型 AI 存储人物、事件、日记、承诺等 12 类记忆。针对中文检索自建 bigram+unigram 倒排索引，术语查询与自然句查询走两套判定规则；召回按 bm25、覆盖率、重要度、时间衰减混合打分。日记双写为 markdown 文件，支持跨机器迁移与 verify 自检。仅依赖 Python 3.9+ 标准库，无 pip 安装、无 HTTP 服务、无加密鉴权，定位为本地私人数据使用。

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

- 零依赖单文件（memory.py + 一个 .db），跨平台直接运行
- 中文 bigram+unigram 倒排索引，术语/自然句双模式查询判定
- 12 个记忆域，含 trigger/outcome、confidence 等字段设计
- 日记双写 markdown，拷贝文件即可迁移与备份

## 适用场景

- 为陪伴型聊天 AI 保存并召回与用户的互动记忆
- 本地管理人物档案、事件、日记等长期记忆数据
- 在低依赖环境下部署可迁移的中文记忆检索

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: 单文件、零依赖、跨平台的角色记忆库。给陪伴型 AI 一个"海马体"：记得人、记得事、记得自己说过什么。
> L33: - **零依赖**：只用 Python 标准库（`sqlite3` / `argparse` / `json` / `re`）。不需要 `pip install`，macOS / Windows / Linux 直接跑。

## 星数曲线

```mermaid
xychart-beta
    title "Nircay/companion-memory 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-07 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `dc8792c3eff8` · [字段定义](../../DATASET.md)*
