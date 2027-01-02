# Xiaoyangy/novel-studio

⭐ 179 · Go · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Xiaoyangy/novel-studio) · 个人维护 · 中文 README

**给长篇小说作者的本地多智能体 AI 章节生成流水线**

用 Go 编写的命令行 AI 小说生成引擎：先冻结全书章纲并做整弧条件预演，再由角色 Agent 在至多 3 章窗口内独立决策，World Arbiter 裁决冲突后逐章渲染、逐章审核，通过审核的正文才进入正史。内置 RAG（BM25/embedding/Qdrant）、SHA-256 绑定、checkpoint 与幂等恢复、Dashboard 看板与单书成本预算。Release 安装无需 Go；文本模型 provider 需自行配置，本地优先不等于默认完全离线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Agent 流水线：Coordinator/Architect/Character Agent/World Arbiter/Writer/Drafter/Editor 分角色协作
- RAG 命中须绑定来源与摘要，快照冻结后供 Drafter 使用
- checkpoint、租约与幂等恢复，中断后重复同一命令可继续
- 按角色路由 provider/model/fallback，预算告警与硬停止

## 适用场景

- 连载几十到几百章时维护人物、伏笔与知识边界
- 用本地项目文件管理模型、RAG 与成本进行小说生产
- 研究多 Agent 写作与可恢复 pipeline 的工程实践

## 场景标签

`多智能体` `AI 写作` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L20: novel-studio 面向长篇小说、网文连载、短篇整书和故事工作室。它把大纲、人物、世界状态、RAG、正文审核与返工从易丢失的聊天上下文，转换成保存在本机、可验证、可恢复的生产流水线。
> L22: 它不是“续写上一段”的聊天壳，也不是所见即所得的桌面编辑器。新规划先冻结全书导航并完成整弧条件预演，再让重要角色在接下来至多 3 章的窗口内独立决策并裁决后果；窗口封存后，才逐章渲染、逐章审核。只有通过审核的正文和实际结果会进入正
> L271: novel-studio 支持按角色选择 provider、model、reasoning effort 和 fallback。当前适配器覆盖 OpenAI、Anthropic、Gemini、OpenRouter、Trusted

## 星数曲线

```mermaid
xychart-beta
    title "Xiaoyangy/novel-studio 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 170 --> 181
    line [171, 172, 173, 174, 175, 176, 177, 178, 179, 180, 179, 178, 179, 179]
```

2026-12-04 171 → 2027-01-02 179（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5be880251997` · [字段定义](../../DATASET.md)*
