# mugar123/papertok

⭐ 148 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/mugar123/papertok) · [官网](https://papertok.app) · 个人维护

**面向科研人员的个性化论文推荐与阅读流应用**

以信息流形式聚合 arXiv、OpenAlex、PubMed、OpenReview 等来源的论文记录，用户先选兴趣领域，再通过 For you 推荐、作者/主题关注、相似论文与引文图谱发现文献；支持原文阅读、PDF/库路径访问、三级 AI 释义（Beginner/University/Researcher）、高亮批注、BibTeX/RIS 导出、Zotero 发送、大学图书馆访问校验与每周邮件更新。前端为 React/Vite，API 跑在 Cloudflare Worker，认证与用户数据用 Firebase。AI 摘要需全文支持且有用量限制，不含仅摘要的改写。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 基于兴趣与关注信号的个性化论文推荐流
- AI 全文释义支持三级阅读水平并标注为 AI 改写
- 引文图谱、相似论文、BibTeX/RIS 导出与 Zotero 对接
- 大学邮箱校验后可走图书馆路由获取全文

## 适用场景

- 跨领域滚动发现未搜到过的相关论文
- 按不同阅读水平获得论文的通俗或专业解释
- 为课题、课程或读书会构建可共享的阅读清单
- 通过 ORCID 与图书馆订阅获取可读全文

## 场景标签

`推荐系统` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L16: PaperTok is a scrollable, personalized feed of scientific papers. Start with a field you
> L81: On the web, **Read article → AI summary** opens an AI adaptation of supported full text when
> L200: Requires **Node 22.18 or later**. The frontend uses React and Vite, the API runs on a

## 星数曲线

```mermaid
xychart-beta
    title "mugar123/papertok 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-26"]
    y-axis "stars" 135 --> 149
    line [136, 137, 136, 138, 139, 142, 143, 144, 145, 146, 147, 148, 148]
```

2026-11-27 136 → 2026-12-26 148（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `60ebb38fe229` · [字段定义](../../DATASET.md)*
