# Qinling-Melon-Farmers/dsh-memoir

⭐ 43 · TypeScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/Qinling-Melon-Farmers/dsh-memoir) · [官网](https://www.npmjs.com/package/dsh-memoir) · 组织维护 · 中文 README

**DSH Agent 的本地项目记忆插件：跨会话延续项目理解**

面向 DeepSeek Harness（DSH）宿主的本地优先项目记忆插件：保存已确认的工作结论、经验教训与后续行动，以有界 Hot Memory 注入新会话 system prompt，并用 BM25 按需召回完整历史。提供 memoir_record/update/read 三个工具、可取消的自动蒸馏提醒、生命周期治理（置顶/归档/替代）与双语 Web/Desktop GUI。无需 embedding、向量数据库或云端服务，npm 包零捆绑运行时依赖；数据存于本地 DSH_HOME，不承诺跨机同步，BM25 为词项检索，不做跨语言语义匹配。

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

- 有界 Hot Memory 注入与冻结前缀快照，预算内自动进入 system prompt
- BM25 本地召回：标题 2.5× 加权、查询 LRU 缓存、GUI 与工具共享检索引擎
- memoir_record/update/read 三工具与生命周期治理，写前返回相似/冲突候选
- 可观察、可取消的自动蒸馏提醒，AND 门控频率条件按 Agent 隔离

## 适用场景

- 新会话继续理解长期开发的项目上下文
- 让 Agent 记录结论与教训并在后续会话按需召回
- 本地工作流中管理项目记忆并提交 PROJECT_MEMORY.md 到 Git

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **让新的 Agent 会话继续理解你的项目。** dsh-memoir 是 DeepSeek Harness（DSH）的本地优先项目记忆插件：保存已确认的工作结论、经验教训和后续行动，以有界 Hot Memory 注入新会话，并用
> L5: 无需 embedding、向量数据库或云端记忆服务；npm 包不捆绑运行时依赖，DSH 与 Zod 4 peer 由宿主提供。适合个人和本地开发工作流，不是原始聊天备份或多人云同步服务。
> L105: ### 本地召回与缓存

## 星数曲线

```mermaid
xychart-beta
    title "Qinling-Melon-Farmers/dsh-memoir 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-12-14", "2026-12-20"]
    y-axis "stars" 39 --> 44
    line [40, 41, 42, 43, 43]
```

2026-11-21 40 → 2026-12-20 43（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `99375490f14f` · [字段定义](../../DATASET.md)*
