# Qinling-Melon-Farmers/dsh-memoir

⭐ 42 · TypeScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/Qinling-Melon-Farmers/dsh-memoir) · [官网](https://www.npmjs.com/package/dsh-memoir) · 组织维护 · 中文 README

**给 DSH Agent 用户跨会话项目记忆的本地插件**

DeepSeek Harness（DSH）的本地优先项目记忆插件：保存已确认结论、经验教训与后续行动，以有界 Hot Memory 注入新会话，并按需用 BM25 召回完整历史。提供 memoir_record/update/read 三个工具与 Web/Desktop 双语 GUI，支持自动蒸馏提醒、生命周期治理（置顶/归档/替代）与诊断。无 embedding 与外部服务，npm 包零运行时依赖；数据存于 DSH_HOME 本地文件，适合个人本地开发工作流。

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

- 有界 Hot Memory 注入与 BM25 本地召回，无 embedding 或向量库
- 三个 Agent 工具（record/update/read）带来源与生命周期治理
- Web/Desktop 中英 GUI 支持浏览、检索、快照预览与诊断
- 提供 dsh-memoir-repair 旧会话日志恢复 CLI

## 适用场景

- 让新会话直接延续此前项目上下文，不用重复交代背景
- 本地保存工作结论与教训并随时检索
- 控制注入新会话的记忆 token 预算以利缓存

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **让新的 Agent 会话继续理解你的项目。** dsh-memoir 是 DeepSeek Harness（DSH）的本地优先项目记忆插件：保存已确认的工作结论、经验教训和后续行动，以有界 Hot Memory 注入新会话，并用
> L5: 无需 embedding、向量数据库或云端记忆服务；npm 包不捆绑运行时依赖，DSH 与 Zod 4 peer 由宿主提供。适合个人和本地开发工作流，不是原始聊天备份或多人云同步服务。
> L63: ### 工作原理

## 星数曲线

```mermaid
xychart-beta
    title "Qinling-Melon-Farmers/dsh-memoir 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-19", "2026-11-23", "2026-11-26", "2026-12-06"]
    y-axis "stars" 35 --> 43
    line [36, 39, 40, 41, 42, 42]
```

2026-11-06 36 → 2026-12-06 42（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c9563d1496fa` · [字段定义](../../DATASET.md)*
