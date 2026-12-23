# 1173591564/memory-manage

⭐ 164 · TypeScript · 推送 2026-12-13 · [GitHub](https://github.com/1173591564/memory-manage) · 个人维护 · 中文 README

**给 LLM Agent 的四层长期记忆引擎库**

面向 LLM Agent 的 TypeScript 长期记忆引擎，提供 L0 工作记忆 / L1 用户画像 / L2 确定性 Q↔A Block / L3 冷细节储藏室四层结构，配合 FTS5 词法倒排、Int8 向量池、纯图书管理员子代理与只读核验逃生口，做写穿透自动分流与跨会话统一召回编排。可脱离宿主独立运行（Node 22+）或经 configureMemoryHost 嵌入宿主应用。README 附 C-MTEB DuRetrieval、LongMemEval_S、LongMemEval-V2 的实测数据与实验账本，评测使用 deepseek-flash 作为 Reader。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四层记忆结构 + 写穿透自动分流与跨会话召回编排
- 零第三方运行时依赖，基于 Node 22+ 原生 node:sqlite (FTS5)
- Int8 向量池常驻内存，支持 Schema 原位零重算迁移
- 提供 LongMemEval-V2 评测套件复现指南

## 适用场景

- 为多轮长对话 Agent 增加跨会话记忆与偏好召回
- 把工具/MCP 返回的长文本与核心对话语义分流存储
- 复现 LongMemEval 系列长记忆基准评测

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: > **面向 LLM Agent 的零运行时依赖四层长期记忆引擎**
> L7: - `mvp-3` (**默认分支 / 当前主线**)：零运行时依赖 TypeScript 四层记忆引擎（L0 工作记忆 / L1 独立用户画像 / L2 确定性 `Q↔A` Block / L3 外部冷细节储藏室 + `detai
> L112: ### 方式 2：作为外部引擎嵌入宿主应用（如 `git submodule`）

## 星数曲线

```mermaid
xychart-beta
    title "1173591564/memory-manage 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-20", "2026-12-23"]
    y-axis "stars" 162 --> 187
    line [185, 184, 185, 184, 170, 164, 164]
```

2026-11-24 185 → 2026-12-23 164（-21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e145f1dc902c` · [字段定义](../../DATASET.md)*
