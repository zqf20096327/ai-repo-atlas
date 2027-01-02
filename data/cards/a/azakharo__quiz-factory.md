# azakharo/quiz-factory

⭐ 13 · TypeScript · 推送 2026-12-25 · [GitHub](https://github.com/azakharo/quiz-factory) · 个人维护

**面向编辑部的 LLM 测验生成 Web 应用：抓趋势、生成 5 种测验**

面向编辑部与内容工作室的 Web 应用：通过 RSS 与 Habr JSON API 抓取 24 小时热门文章并计算 trend score，切分原文为带引用的素材片段，再经 BullMQ 队列由 LLM 按结构化 JSON 输出生成 5 种格式测验（事实问答、图片猜题、真假判断、细节题、人格测试）。每个问题保留来源引用与深链；编辑端提供审核、编辑与 is_verified 保护，玩家端提供自适应难度作答与本地历史。技术栈为 Fastify、Drizzle、React、PostgreSQL、Redis。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次操作生成 5 种格式测验，五个独立后台任务分阶段执行并可单步重试
- 每个问题存储 source_material_id、引用原文与 Text Fragments 深链可溯源
- is_verified 标记保护已审校问题，重新生成时仅补缺失项
- 玩家端基于答题连击的自适应难度与编辑端生成参数画像两套独立适配机制

## 适用场景

- 为热点文章批量产出可溯源的互动测验内容
- 编辑部审核、修订并管理 AI 生成的题库
- 读者端自适应难度的测验作答与结果统计

## 场景标签

`AI 写作` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L26: - **Генерация пяти опросников** одним действием. Пять независимых фоновых задач создают:
> L92:  `fetching_context` → `llm_generating` → `validating_media` → `saving`.
> L96: 5. LLM возвращает строго типизированный JSON (Structured Outputs). Каждый вопрос содержит

## 星数曲线

```mermaid
xychart-beta
    title "azakharo/quiz-factory 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 15
    line [13, 14, 13, 13]
```

2026-12-30 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c6e73ffb6d9d` · [字段定义](../../DATASET.md)*
