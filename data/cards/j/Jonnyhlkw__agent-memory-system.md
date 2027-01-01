# Jonnyhlkw/agent-memory-system

⭐ 4 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Jonnyhlkw/agent-memory-system) · 个人维护 · 中文 README

**给 AI 助手用的纯文件分仓式长期记忆方法论与工具**

一套不依赖向量数据库的文件型长期记忆系统：MEMORY.md 只存底线与场景索引，细节按场景落到 scenes/*.md，每日日志做原始存档。配套 memory.py 提供 init/route/add/search/check/stats 等命令，纯 Python 标准库零依赖，全部命令支持 --json。写入纪律要求用户纠正当场改记忆并立规矩，方法经 5 次使用加 2 次改进才升级成技能；另有 memory-curator 扫描工具输出冲突与健康分报告，处置需人工裁决。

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

- 四层分仓架构：核心层/场景层/原始层/参考层，按场景索引路由读取
- 方法账本 5+2 规矩：方法用满 5 次且改进 2 次才升级成技能
- memory.py 一键 init 配置，纯 Python 标准库零依赖，命令支持 --json
- memory-curator 扫描冲突、过期、时序并输出可解释健康分

## 适用场景

- 给个人或小团队的 AI 助手搭建可审计的长期记忆
- 解决助手引用过期决定、新旧记忆冲突的问题
- 把对话中验证过的方法沉淀成可复用技能

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: > A file-based, scene-routed long-term memory methodology for AI assistants: a lean core file that only holds bottom
> L5: 记忆神器：一套给 AI 助手用的长期记忆方法论——纯文件、按场景分仓、按需读取，记忆能自查内容冲突（健康分裁决），不只是查存储坏没坏。它不依赖向量数据库，不把全部记忆塞进上下文，而是把记忆当成一套有纪律的档案系统来经营——核心文件只
> L48: python3 memory.py init ~/memory          # 一键生成 MEMORY.md + scenes/ + 方法账本 + 纪律片段，不覆盖已有文件

## 星数曲线

```mermaid
xychart-beta
    title "Jonnyhlkw/agent-memory-system 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4b35a8a0d6e8` · [字段定义](../../DATASET.md)*
