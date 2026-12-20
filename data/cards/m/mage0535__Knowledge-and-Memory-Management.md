# mage0535/Knowledge-and-Memory-Management

⭐ 11 · Python · 推送 2026-06-30 · [GitHub](https://github.com/mage0535/Knowledge-and-Memory-Management) · [官网](https://github.com/mage0535/hermes-memory-installer) · 个人维护 · 中文 README

**为 AI Agent 提供知识采集、笔记生成、检索与云盘同步的插件**

定位为 hermes-memory-installer 的能力扩展层，覆盖知识采集→笔记生成→语义检索→云盘同步全链路。含 40+ 采集分析工具：9 个网页引擎、12 个视频工具（含 ASR/OCR 引擎）、10 个文档/OCR 工具、知识管理与精炼工具；通过 rclone 驱动 12+ 云盘双向同步，FTS5+Hindsight+gbrain 三层召回，10 个 cron 定时任务编排。依赖 Python 3.10+，安装脚本自动检测 Agent 环境与系统工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 40+ 采集分析工具：网页/视频/文档/文章多源采集
- 三层召回（FTS5 + Hindsight 语义 + gbrain 关键词）
- rclone 统一驱动 12+ 云盘双向同步
- 10 cron 体系的自动化调度与知识发现管线

## 适用场景

- 把网页、视频、书籍批量采集进个人知识库
- 让 Agent 跨域检索已有笔记并自动补全全网信息
- 多云盘间自动双向同步与定时备份笔记
- PDF/EPUB 书籍自动分割、提取为结构化笔记

## 场景标签

`知识库管理` `知识图谱` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L5: > 📦 **定位**：hermes-memory-installer 的能力扩展层。
> L18: 采集层（40+ 工具）  →  分析层（AI 处理）  →  存储层（三层记忆）
> L29: |**笔记 RAG**|`src/notes_rag/`|语义搜索、向量检索、三层上下文召回|
> L30: |**云盘同步**|`src/cloud_sync/`|rclone 统一驱动，12+ 云盘双向同步|

## 星数曲线

```mermaid
xychart-beta
    title "mage0535/Knowledge-and-Memory-Management 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-20"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-16 11 → 2026-12-20 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `b014fa0c04f7` · [字段定义](../../DATASET.md)*
