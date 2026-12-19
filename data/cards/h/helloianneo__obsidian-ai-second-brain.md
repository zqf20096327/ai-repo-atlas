# helloianneo/obsidian-ai-second-brain

⭐ 336 · MIT · 推送 2026-12-15 · [GitHub](https://github.com/helloianneo/obsidian-ai-second-brain) · 个人维护 · 中文 README

**教 Obsidian 用户用 Claude 搭 AI 管理的个人知识库**

一份面向 Obsidian 笔记用户的搭建教程仓库：通过安装 Obsidian、Claudian 插件与 Claude Code，并把仓库提供的 CLAUDE.md 规则文件复制到 vault 根目录，让 Claude 直接读写笔记。核心机制包括 raw/ 只读素材目录、wiki/ AI 维护知识库、index.md 索引与 log.md 日志；提供 ingest（消化素材入库）、query（基于笔记回答）、lint（索引/链接体检）三个操作。按 4 阶段 12 步组织，全程无需写代码；依赖 Claude Pro 或 Max 付费订阅（$20/月起），且 Claudian 仅支持桌面端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 CLAUDE.md 规则文件，定义 ingest/query/lint 三个触发行为
- raw/ 目录只读设计，保证原始素材不被 AI 修改
- lint 检查索引缺失、链接失效、孤立页面与事实矛盾
- 知识库通过 index.md 索引定位，无需一次读取全部文件

## 适用场景

- 把文章、PDF、截图等素材整理成个人 wiki
- 基于自己的笔记向 AI 提问并获得页面引用
- 批量消化已有的 Obsidian 笔记并建立交叉引用
- 定期体检知识库的索引与链接健康度

## 场景标签

`知识库管理` `教程课程` · 领域:知识与检索

## 证据(README 行号)

> L7: **怎么用：** 把仓库里的 `CLAUDE.md` 复制到你的 Obsidian vault 根目录，按下面的步骤走一遍就行。或者直接把这份 README 扔给 AI 助手，让它一步步帮你配好目录结构、规则文件、索引和日志——你跟
> L9: 一句话：**让 AI 帮你管笔记，你只管往里扔素材和提问。**
> L36: **Claudian** 是让 Claude 直接住进你的 Obsidian vault 里的插件。不是那种聊天框贴过去再贴回来的用法，是 AI 直接能读你的笔记、写新笔记、改旧笔记。你的 vault 就是它的工作目录。

## 星数曲线

```mermaid
xychart-beta
    title "helloianneo/obsidian-ai-second-brain 星数(近 15 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 322 --> 336
    line [323, 324, 325, 326, 327, 328, 329, 330, 331, 329, 331, 332, 333, 334, 335]
```

2026-11-20 323 → 2026-12-19 335（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `393c4a5a9933` · [字段定义](../../DATASET.md)*
