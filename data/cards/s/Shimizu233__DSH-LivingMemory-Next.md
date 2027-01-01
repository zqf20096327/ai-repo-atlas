# Shimizu233/DSH-LivingMemory-Next

⭐ 4 · TypeScript · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/Shimizu233/DSH-LivingMemory-Next) · 个人维护 · 中文 README

**DeepSeek Harness 的本地长期记忆插件，自动提取与召回对话记忆**

面向 DeepSeek Harness（DSH）宿主的本地记忆插件：按轮数/会话结束/启动补跑从对话中提炼事实、偏好、关系、计划与经历，在新一轮输入前自动注入相关记忆。检索采用 FTS5+jieba、向量余弦、图谱 Personalized PageRank、重要性与时间衰减的混合通道，可选 rerank 精排；数据存于本机 SQLite，向量化/精排服务不可用时回退本地关键词与图谱召回。提供 memory/memory_write 两个 Agent 工具、记忆生命周期管理和 Web 看板（含 2D/3D 图谱）。需 DSH ^0.2.3-alpha.3 与 Node.js >=22.5。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：FTS5+jieba、向量、图谱 PageRank、时间衰减融合，可加 rerank
- 本地 SQLite 存储，不依赖外部记忆服务，向量/精排失败时 fail-open 回退
- 提供 memory/memory_write 工具与记忆强化、休眠、过期、合并生命周期
- Web 看板支持记忆编辑、召回测试与 2D/3D 知识图谱

## 适用场景

- 给 DSH 上的 Agent 加上跨会话的长期记忆
- 在本机保存对话记忆并控制隐私与凭据
- 用知识图谱看板查看和整理记忆

## 场景标签

`Agent 记忆` `知识图谱` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3: LivingMemory 是一个本地长期记忆插件。它从对话中提炼记忆，在后续对话中自动召回相关内容，并提供记忆工具、生命周期管理和 2D/3D 知识图谱看板。
> L12: - **混合检索**：融合 FTS5 + jieba、向量余弦、知识图谱 Personalized PageRank、重要性与时间衰减，并可追加 rerank 精排。
> L20: - DeepSeek Harness `^0.2.3-alpha.3`

## 星数曲线

```mermaid
xychart-beta
    title "Shimizu233/DSH-LivingMemory-Next 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `9e453cfed22e` · [字段定义](../../DATASET.md)*
