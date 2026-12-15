# danicuki/saudade

⭐ 5 · Python · AGPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/danicuki/saudade) · 个人维护

**本地运行的个人关系管理器：从邮件与聊天归档重建人脉地图**

Saudade 从 Gmail Takeout、通讯录、Signal、WhatsApp、Telegram、LinkedIn、Facebook、Twitter/X 等导出归档构建人脉地图：按亲密度排序联系人、环形温度地图、自动聚合的社交圈与关系图谱，并提供 Ask 自然语言问答（计数与日期直接来自 SQLite，开放问题由本地模型回答并引用出处）与个性化外联草稿。全部在本机用本地模型（经 Ollama）运行，数据默认不出机器；界面仅绑定 127.0.0.1，远程访问需 SSH 端口转发。日常通过 uv 运行 web UI 与 update 流水线（22 步，含备份、嵌入、话题、去重）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 8 类邮件/聊天导出归档重建人脉亲密度、圈子与关系图谱
- Ask 问答：计数来自 SQLite，开放问题由本地模型引用原文作答
- 外联草稿可经 WhatsApp 预填、Signal/Telegram 剪贴板发送，支持 Substack CSV 导出
- 数据本地优先，界面仅绑定 127.0.0.1，重复判定等人工决策在重建后保留

## 适用场景

- 整理多年邮箱与聊天记录，找出疏远的朋友并主动联系
- 把各平台重复身份合并审阅，维护一份私人通讯录
- 用自然语言查询自己的社交档案（如某年联系最多的人）
- 向选定联系人批量分享文章并逐条审核个性化草稿

## 场景标签

`数据分析` `知识库管理` · 领域:效率与自动化

## 证据(README 行号)

> L7: Saudade is a private, local-first personal relationship manager (PRM). It builds a map of the
> L10: and how to reach them today, so you can reconnect on purpose. Everything runs on your machine,
> L114:  come straight from SQLite; open-ended questions are answered by the local model reading

## 星数曲线

```mermaid
xychart-beta
    title "danicuki/saudade 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-15"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-10 4 → 2026-12-15 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `5fea0d1e5871` · [字段定义](../../DATASET.md)*
