# Azimml/RAG-Architecture

⭐ 12 · Python · 推送 2026-07-24 · [GitHub](https://github.com/Azimml/RAG-Architecture) · 个人维护

**多路数据融合的 RAG 聊天架构：仅凭检索上下文回答、低置信转人工**

以 FastAPI 为载体的通用 RAG 参考实现，将五条独立数据路（稠密语义、BM25 词法、结构化事实直查、原站实时抓取、人工接管队列）汇入统一评分层后产出回答；低置信度或用户主动要求时把对话移交人工坐席。参考场景是一个乌兹别克语/俄语双语招聘门户客服助手（网页挂件 + Telegram 机器人），检索核心不限定领域。依赖 OpenAI API 做嵌入与生成，无本地模型路径；索引为进程内 NumPy 矩阵，文件存储，定位单节点部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五路检索融合：稠密向量 + Okapi BM25 + 结构化事实确定性直答 + 实时抓取 + 人工接管
- 有序路由管线：语言解析→转人工→范围门控→结构化事实→有据生成→置信检查
- 提供 FastAPI 流式聊天接口、Telegram 通道、管理端 FAQ CRUD 与事件分析
- numpy 索引 + 扩展点文档化：新数据路/新结构化事实/新语言均可插拔

## 适用场景

- 给网站或 Telegram 搭建带人工兜底的客服问答助手
- 在同一系统中混合语义检索、关键词检索与结构化事实回答
- 需要每条回答附带来源链接、拒绝凭模型记忆作答的场景

## 场景标签

`RAG` `聊天机器人` `语义搜索` · 领域:对话与助手

## 证据(README 行号)

> L4: **multiple data routes** into one grounded, multilingual chat API. The
> L6: assistant for a careers portal, served over a web widget and a Telegram bot,
> L71: 5. **Grounded generation** — otherwise, retrieve context, build a constrained

## 星数曲线

```mermaid
xychart-beta
    title "Azimml/RAG-Architecture 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10"]
    y-axis "stars" 9 --> 13
    line [10, 12, 12]
```

2026-12-04 10 → 2026-12-10 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `6679826178d8` · [字段定义](../../DATASET.md)*
