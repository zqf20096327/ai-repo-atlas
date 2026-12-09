# yologdev/yopedia

⭐ 77 · TypeScript · 推送 2026-12-07 · [GitHub](https://github.com/yologdev/yopedia) · [官网](https://yologdev.github.io/yopedia/) · 组织维护

**给人类与 AI agent 共读共写的双面向 wiki 知识库**

一个由 AI agent 自主构建与维护的 wiki 应用：人类面向 Markdown + YAML frontmatter + wikilinks 的页面，每个声明带引用、置信度与过期标记；agent 面向的形式作为开放问题随项目演进。六个专职 agent（PM/Build/Review 等）经 GitHub Issues 协作，由 harness 以机械检查、自动回退保障质量，宣称无人类写代码。技术栈为 Next.js + pnpm，提供 ingest、query、lint、graph view、CLI 与 Docker。定位为反 RAG：累积而非每次查询重推导。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个专职 agent 经 GitHub Issues 形成自愈式构建管线
- 每页带引用、置信度与过期标记的可审计知识页
- 对比 agent memory/RAG/维基百科等类别的差异化定位（累积 vs 重推导）
- 安全机制：boundary nonce、内容消毒、作者白名单、自动回退

## 适用场景

- 团队与多个 agent 共享一份可溯源的知识库
- 研究 agent 自主持续构建软件的实验场景
- 需要一个人类可读、agent 可消费的双面向 wiki

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L24: **Human surface:** Markdown files with YAML frontmatter, wikilinks between concepts, sources cited inline, confiden
> L28: **Not RAG.** RAG re-derives every query. yopedia accumulates — pages update, contradictions reconcile on talk pages

## 星数曲线

```mermaid
xychart-beta
    title "yologdev/yopedia 星数(近 4 点)"
    x-axis ["2026-11-10", "2026-11-12", "2026-12-04", "2026-12-09"]
    y-axis "stars" 74 --> 78
    line [75, 76, 77, 77]
```

2026-11-10 75 → 2026-12-09 77（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 low · 依据 README sha `3f8e34b1f3d2` · [字段定义](../../DATASET.md)*
