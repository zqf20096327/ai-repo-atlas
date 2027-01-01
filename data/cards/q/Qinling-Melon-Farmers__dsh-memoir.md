# Qinling-Melon-Farmers/dsh-memoir

⭐ 46 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Qinling-Melon-Farmers/dsh-memoir) · [官网](https://www.npmjs.com/package/dsh-memoir) · 组织维护 · 中文 README

**给 DSH Agent 加跨会话本地项目记忆的插件**

dsh-memoir 是 DeepSeek Harness（DSH）的本地优先项目记忆插件：通过 memoir_record/update/read 三个工具保存与召回已确认的工作结论、教训和后续行动，新会话经有界 Hot Memory 注入 system prompt，历史按 BM25 词项检索按需召回；提供中英 Web/Desktop 双语 GUI、自动蒸馏提醒、来源溯源与诊断面板。不使用 embedding、向量库或云端服务，npm 包零捆绑运行时依赖（DSH 与 Zod 4 为 peer）。适合个人本地开发工作流，非多人云同步。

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

- memoir_record/update/read 三工具读写记忆，写前返回相似/冲突候选
- BM25 词项检索（标题 2.5× 加权、查询 LRU 缓存），无 embedding 与外部服务
- 有界 Hot Memory 冻结前缀注入，token 预算可配置（默认 900/硬上限 1200）
- 提供 zh/en/de/ru 四语 Agent 文案与中英 Web/Desktop GUI

## 适用场景

- 新会话自动续接此前项目的已确认结论与下一步
- 在 GUI 中浏览、编辑、归档项目历史记忆并检查来源
- 本地 BM25 检索跨会话项目历史，不依赖云端记忆服务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **让新的 Agent 会话继续理解你的项目。** dsh-memoir 是 DeepSeek Harness（DSH）的本地优先项目记忆插件：保存已确认的工作结论、经验教训和后续行动，以有界 Hot Memory 注入新会话，并用
> L5: 无需 embedding、向量数据库或云端记忆服务；npm 包不捆绑运行时依赖，DSH 与 Zod 4 peer 由宿主提供。适合个人和本地开发工作流，不是原始聊天备份或多人云同步服务。
> L70: 提醒须满足 AND 门控，是否落盘以工具实际保存结果为准；手动写入不需要先有提醒。BM25 召回与 Hot Memory 选择分别读取结构化记忆，选择器不依赖 BM25 搜索结果。

## 星数曲线

```mermaid
xychart-beta
    title "Qinling-Melon-Farmers/dsh-memoir 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-14", "2026-12-24", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 41 --> 47
    line [42, 43, 44, 45, 46, 46]
```

2026-12-02 42 → 2027-01-01 46（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `fd39a9f86da9` · [字段定义](../../DATASET.md)*
