# khuynh22/paper-deck

⭐ 17 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/khuynh22/paper-deck) · [官网](https://www.ppdeck.com/) · 个人维护

**面向 AI/ML 研究者的论文聚合与跨设备阅读应用**

多用户响应式 Web 应用，聚合 arXiv、Hugging Face Daily Papers、Semantic Scholar 等来源的 AI/ML 论文，按 arXiv ID 去重合并并提供 Latest/Trending/Famous 三种视图。支持收藏论文到个人库、内置阅读器（arXiv HTML 与 pdf.js 回退）、滚动位置与"读到此处"标记按用户按论文持久化并跨设备同步。本地运行需 Node 20+、pnpm 与 Docker（本地 Supabase），MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个来源按 arXiv ID 去重合并，Latest/Trending/Famous 三种视图
- 内置阅读器：arXiv HTML（MathML 安全）与 pdf.js 页级回退
- 滚动位置与"读到此处"高亮按用户持久化，跨手机与 PC 同步
- 账号体系基于 Supabase，提供本地开发与部署文档

## 适用场景

- 集中跟踪每天新出的 AI/ML 论文
- 收藏论文并在手机与电脑间续读
- 按热度或引用量浏览重要论文

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: Your AI/ML research, on one deck. A responsive, multi-user web app that aggregates
> L18: - **One deduplicated corpus, three views** — Latest (arXiv), Trending (Hugging Face
> L20: - **Sources** — arXiv, Hugging Face Daily Papers, Semantic Scholar, Google Scholar

## 星数曲线

```mermaid
xychart-beta
    title "khuynh22/paper-deck 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-02 17 → 2027-01-01 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `0f893af21cef` · [字段定义](../../DATASET.md)*
