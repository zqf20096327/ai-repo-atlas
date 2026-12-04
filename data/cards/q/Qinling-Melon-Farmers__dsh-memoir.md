# Qinling-Melon-Farmers/dsh-memoir

⭐ 42 · TypeScript · Apache-2.0 · 推送 2026-11-19 · [GitHub](https://github.com/Qinling-Melon-Farmers/dsh-memoir) · [官网](https://www.npmjs.com/package/dsh-memoir) · 组织维护 · 中文 README

**给 DSH Agent 提供跨会话本地项目记忆的插件**

DeepSeek Harness（DSH）的本地优先项目记忆插件：保存已确认的工作结论、经验教训与后续行动，以有界 Hot Memory 注入新会话 system prompt，并用 BM25 按需召回完整历史。提供 memoir_record/update/read 三个 Agent 工具、自动蒸馏提醒、来源溯源、快照冻结前缀与查询 LRU 缓存，附带中英双语 Web/Desktop GUI 与诊断面板。无 embedding、无向量库、无云端服务，npm 包零捆绑运行时依赖，需宿主提供 DSH 与 Zod 4。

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

- 有界 Hot Memory 注入与 BM25 本地召回，无需 embedding 或外部服务
- memoir_record/update/read 工具带相似/冲突候选、supersede 等治理机制
- session/turn 来源溯源与自动蒸馏提醒（AND 门控、可取消）
- 中英双语 Web/Desktop GUI 与索引/缓存/快照诊断

## 适用场景

- 让新的 Agent 会话继续理解项目既定结论与上下文
- 本地检索项目历史中的经验教训与后续行动
- 在 Web/Desktop 界面浏览、编辑与治理项目记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **让新的 Agent 会话继续理解你的项目。** dsh-memoir 是 DeepSeek Harness（DSH）的本地优先项目记忆插件：保存已确认的工作结论、经验教训和后续行动，以有界 Hot Memory 注入新会话，并用
> L5: 无需 embedding、向量数据库或云端记忆服务；npm 包不捆绑运行时依赖，DSH 与 Zod 4 peer 由宿主提供。适合个人和本地开发工作流，不是原始聊天备份或多人云同步服务。

## 星数曲线

```mermaid
xychart-beta
    title "Qinling-Melon-Farmers/dsh-memoir 星数(近 7 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-23", "2026-11-26", "2026-12-04"]
    y-axis "stars" 35 --> 43
    line [38, 36, 39, 40, 41, 42, 42]
```

2026-11-01 38 → 2026-12-04 42（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `2e02bc6a2137` · [字段定义](../../DATASET.md)*
