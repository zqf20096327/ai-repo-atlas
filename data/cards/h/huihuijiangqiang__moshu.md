# huihuijiangqiang/moshu

⭐ 72 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/huihuijiangqiang/moshu) · [官网](https://ms.moshu-novel.com/) · 个人维护 · 中文 README

**面向中文长篇网文作者的 AI 小说写作工作台**

自部署的 Web 写作平台，覆盖从开书向导到导出交付的流程：生成设定与总纲、章节候选逐段采纳、长篇分段续写、人物/世界观设定库、时间线与一致性守卫、自然化审查、AI 来源账本、团队审稿与版本历史，另支持 TXT/Markdown/DOCX/EPUB 导出、作品 JSON 备份及漫剧静态分镜管理。生成通过平台模型网关或个人 BYOK 服务完成，本地嵌入可用 Ollama；需 Docker 与 Compose v2 部署，依赖 PostgreSQL/pgvector 与 Redis；支持用量积分计费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 章节候选逐段接受/拒绝与 AI 来源账本（JSON 导出）
- 长篇分段续写，按章推进并保存分段进度
- 设定库 + 向量检索（pgvector）+ 一致性守卫
- 漫剧分镜批量规划与人物视觉档案

## 适用场景

- 连载长篇网文时维护大纲、章纲与人物伏笔
- 用 AI 生成整章或分段草稿后逐段审阅采纳
- 自部署带计费的多人写作/审稿平台
- 把章节拆成漫剧静态分镜制作包

## 场景标签

`AI 写作` `RAG` · 领域:内容生成

## 证据(README 行号)

> L3: **给长篇小说作者的开源 AI 写作工作台。** 从一句灵感写到连载后期，你可以边写边改大纲，随手查人物和伏笔，逐段决定哪些 AI 草稿值得留下。完稿后可导出电子书，也可以把章节拆成漫剧分镜。
> L222: 前端使用 Vue 3、TypeScript 和 Tiptap。后端使用 FastAPI、SQLAlchemy、PostgreSQL 16 与 pgvector。Redis 和 Celery 负责异步任务，`dispatcher`

## 星数曲线

```mermaid
xychart-beta
    title "huihuijiangqiang/moshu 星数(近 8 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-13", "2026-12-25", "2026-12-28", "2026-12-29"]
    y-axis "stars" 65 --> 73
    line [66, 67, 68, 69, 70, 71, 72, 72]
```

2026-11-30 66 → 2026-12-29 72（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `cd322c32b2b2` · [字段定义](../../DATASET.md)*
