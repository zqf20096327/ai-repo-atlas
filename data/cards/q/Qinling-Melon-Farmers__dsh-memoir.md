# Qinling-Melon-Farmers/dsh-memoir

⭐ 44 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Qinling-Melon-Farmers/dsh-memoir) · [官网](https://www.npmjs.com/package/dsh-memoir) · 组织维护 · 中文 README

**DSH 的本地项目记忆插件：跨会话保留结论并用 BM25 召回**

面向 DeepSeek Harness（DSH）宿主的本地优先项目记忆插件：将已确认的工作结论、教训与后续行动保存为结构化记忆，新会话通过有界 Hot Memory 注入，完整历史用 BM25 按需召回，含查询 LRU 缓存、来源溯源与生命周期治理（更新/替代/归档）。提供 Web/Desktop 双语 GUI 与 memoir_record/update/read 三个工具，支持自动蒸馏提醒与四语配置。无 embedding 与外部服务，npm 包零捆绑运行时依赖，仅适配声明范围内的 DSH 宿主版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 有界 Hot Memory 注入新会话，BM25 按需召回完整历史
- 三个记忆工具支持写入前相似/冲突候选检查与 supersede/update 裁决
- 本地 LRU 查询缓存与诊断面板（索引、命中率、检索耗时）
- 中/英/德/俄四语 Agent 配置，独立于 GUI 语言

## 适用场景

- 让新的 Agent 会话继续了解项目已有的结论和教训
- 个人本地开发中保存跨会话的工作进展与下一步行动
- 在 GUI 中检索、核对和管理项目历史记忆

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L3: **让新的 Agent 会话继续理解你的项目。** dsh-memoir 是 DeepSeek Harness（DSH）的本地优先项目记忆插件：保存已确认的工作结论、经验教训和后续行动，以有界 Hot Memory 注入新会话，并用
> L5: 无需 embedding、向量数据库或云端记忆服务；npm 包不捆绑运行时依赖，DSH 与 Zod 4 peer 由宿主提供。适合个人和本地开发工作流，不是原始聊天备份或多人云同步服务。
> L70: 提醒须满足 AND 门控，是否落盘以工具实际保存结果为准；手动写入不需要先有提醒。BM25 召回与 Hot Memory 选择分别读取结构化记忆，选择器不依赖 BM25 搜索结果。

## 星数曲线

```mermaid
xychart-beta
    title "Qinling-Melon-Farmers/dsh-memoir 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-14", "2026-12-24", "2026-12-26"]
    y-axis "stars" 41 --> 45
    line [42, 43, 44, 44]
```

2026-11-27 42 → 2026-12-26 44（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `715a7e452e8e` · [字段定义](../../DATASET.md)*
