# davertor/take-notes

⭐ 21 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/davertor/take-notes) · 个人维护

**把视频/文章/论文转成教学式 HTML 学习笔记的 Agent 技能**

以 Agent Skill 形式发布的笔记生成工具：用户用 /take-notes 命令指向 YouTube 视频、网页文章、arXiv 论文、Google Slides 或 GitHub 仓库，技能读取来源后按内容类型选择体裁模板（论述/工具集/菜谱）生成单个自包含 HTML 页面，写入本地 ~/take-notes/ 目录。支持多来源合并为一条笔记、focus 参数缩小抓取范围、主题配色、闭合标签词表与多语言配置。无字幕视频需本地 Parakeet 转写或 API key。输出另有 Markdown 与 Anki 格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 YouTube/文章/arXiv/Slides/仓库等多类来源，多 URL 合并为一条笔记
- 按内容体裁路由模板（offprint/fieldguide/recipe），可用自定义 playbook 扩展
- 生成自包含 HTML 存于本地磁盘，附画廊归档与主题系统
- focus 参数缩小抓取范围以减少 token 消耗

## 适用场景

- 把一小时的视频整理成带时间戳索引的学习笔记
- 把论文和实现仓库合并成一条对照笔记
- 为本地 HTML 笔记归档建立标签体系并批量重打标

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L1: take·notes — turns a video, article, paper, or repo into didactic study notes, one self-contained HTML page you keep
> L8: **Notes you can learn from — not a transcript dump, not a one-paragraph summary.**
> L10: Point it at a video, an article, a paper, a slide deck or a repo, or at several at once to fold them into one note.

## 星数曲线

```mermaid
xychart-beta
    title "davertor/take-notes 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-18", "2026-12-26"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-27 20 → 2026-12-26 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 low · 依据 README sha `c8908ddd6de3` · [字段定义](../../DATASET.md)*
