# Qinling-Melon-Farmers/dsh-memoir

⭐ 45 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Qinling-Melon-Farmers/dsh-memoir) · [官网](https://www.npmjs.com/package/dsh-memoir) · 组织维护 · 中文 README

**给 DeepSeek Harness Agent 加跨会话本地项目记忆**

DSH 的本地优先记忆插件：Agent 可通过 memoir_record/update/read 三个工具写入与召回结构化记忆（work/lessons/actions/note），有界 Hot Memory 自动注入新会话 system prompt，完整历史用 BM25 按需检索，附带写入来源（session/turn）追踪、生命周期治理（归档/替代/恢复）与中英双语 Web/Desktop GUI。npm 包零运行时依赖，DSH 与 Zod 4 为 peer，由宿主提供；不含 embedding、向量库或云端服务，跨机器不自动同步。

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

- 三个 Agent 工具：record/update/read，写前返回相似或冲突候选
- BM25 本地召回（中文 2/3-gram 分词、标题 2.5× 加权）+ 查询 LRU 缓存
- 有界 Hot Memory 注入与冻结前缀设计，面向 prompt cache
- 可取消的自动蒸馏收尾回合与中英德俄四语 Agent 文案

## 适用场景

- 让新会话接着理解上次工作结论、教训与待办
- 本地检索项目长期积累的决策与规则，替代聊天备份
- 对记忆做体检、归档、替代等治理而保留完整历史

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **让新的 Agent 会话继续理解你的项目。** dsh-memoir 是 DeepSeek Harness（DSH）的本地优先项目记忆插件：保存已确认的工作结论、经验教训和后续行动，以有界 Hot Memory 注入新会话，并用
> L5: 无需 embedding、向量数据库或云端记忆服务；npm 包不捆绑运行时依赖，DSH 与 Zod 4 peer 由宿主提供。适合个人和本地开发工作流，不是原始聊天备份或多人云同步服务。
> L23: dsh plugin --profile web add dsh-memoir@0.11.1

## 星数曲线

```mermaid
xychart-beta
    title "Qinling-Melon-Farmers/dsh-memoir 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-14", "2026-12-24", "2026-12-27", "2026-12-28"]
    y-axis "stars" 41 --> 46
    line [42, 43, 44, 45, 45]
```

2026-11-29 42 → 2026-12-28 45（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f952a53ccb33` · [字段定义](../../DATASET.md)*
