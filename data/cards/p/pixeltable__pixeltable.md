# pixeltable/pixeltable

⭐ 1,673 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/pixeltable/pixeltable) · [官网](https://www.pixeltable.com) · 组织维护

**面向生成式 AI 应用的多模态数据库与编排系统**

Pixeltable 是一个面向生成式 AI 与机器学习的数据库和编排系统：以 Python 类声明数据表，将模型推理和媒体转换作为计算列，数据写入时自动运行并存结果，通过 FastAPI 路由以 HTTP 提供服务。内置 PostgreSQL 实例本地运行，亦有云端托管版本；嵌入索引内建，无需单独向量库。需要 Python 3.11+，示例场景需 ffmpeg。面向构建聊天、Agent、图像/视频生成等 AI 应用后端的开发者，以及做数据集整理与模型评测的 ML 团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 计算列机制：模型推理与媒体转换写入数据 schema，数据到达即自动执行
- 物化视图与内建 embedding 索引自动同步，无需独立向量数据库
- 预置多家推理服务集成与 Hugging Face 模型类库
- 提供 Python 与 TypeScript SDK、CLI，以及面向 Claude Code/Codex/Cursor 的 skill

## 适用场景

- 为视频/文档/PDF 问答应用搭建带索引与 HTTP 服务的后端
- 构建带工具与记忆的 Agent 应用后端
- 做模型与 prompt 评测、生产轨迹 golden set 与训练数据版本管理
- 对图像集做自动描述、切块索引并以文本查询检索

## 场景标签

`模型评测` `RAG` `图像视频处理` `多模态` · 领域:评测与运维

## 证据(README 行号)

> L3: # Pixeltable: a database and orchestration system for generative AI and ML
> L40:  What is Pixeltable. Multi-user, transactional database management system: tables, transactions, atomicity and quer

## 星数曲线

```mermaid
xychart-beta
    title "pixeltable/pixeltable 星数(近 12 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-18"]
    y-axis "stars" 1662 --> 1674
    line [1664, 1663, 1664, 1666, 1667, 1668, 1669, 1670, 1671, 1670, 1671, 1673]
```

2026-11-19 1,664 → 2026-12-18 1,673（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c2a4589ac11f` · [字段定义](../../DATASET.md)*
