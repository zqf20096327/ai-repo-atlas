# blue-idea/linkit

⭐ 418 · JavaScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/blue-idea/linkit) · [官网](https://github.com/blue-idea/linkit/releases) · 个人维护 · 中文 README

**本地优先的桌面书签管理器，配 AI 摘要与语义搜索**

面向知识工作者的桌面书签/PKM 工具（Go + Wails + React，SQLite 本地存储，可选 Supabase 自托管云同步），功能含多级分类、集合、浏览器一键导入、链接健康检查、去重、批量操作、知识图谱与 12 套主题。AI 部分需用户自配 OpenAI/DeepSeek 兼容 API 或本地模型（Ollama 等），支持摘要、标签推荐、语义搜索与自然语言策展。注意：本仓库仅提供预编译二进制与安装脚本，应用源码未公开。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地优先 SQLite 存储，无需账号，离线可用
- AI 摘要、标签推荐与自然语言策展集合（需自配模型）
- 全文+语义向量搜索（Cmd/Ctrl+K）与知识图谱可视化
- 免费云同步（Supabase RLS）与链接健康检查、去重

## 适用场景

- 替代浏览器书签和付费稍后读服务，数据留在本地
- 把收藏的链接整理成带标签、笔记和知识图谱的知识库
- 多设备间免费同步书签并检测失效链接

## 场景标签

`知识库管理` `语义搜索` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L19: **Linkit** is a desktop bookmark manager built for knowledge workers. AI summaries, semantic search, and a knowledg
> L28: |**Category**|Bookmark manager · PKM (personal knowledge management) tool|
> L121: > **Note**: Linkit does not provide built-in LLM services or API keys by default; users need to configure their ow

## 星数曲线

```mermaid
xychart-beta
    title "blue-idea/linkit 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 217 --> 436
    line [235, 261, 263, 270, 279, 291, 301, 329, 338, 345, 351, 356, 365, 370, 372, 374, 375, 376, 380, 386, 397, 406, 416, 418, 418]
```

2026-11-08 235 → 2026-12-08 418（+183）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `2ae68763e94f` · [字段定义](../../DATASET.md)*
