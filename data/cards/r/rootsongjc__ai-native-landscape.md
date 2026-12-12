# rootsongjc/ai-native-landscape

⭐ 43 · JavaScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/rootsongjc/ai-native-landscape) · [官网](https://landscape.jimmysong.io) · 个人维护 · 中文 README

**为开发者提供开源 AI 原生项目的人工策展目录**

一个由人工维护并打分的开源 AI Native 项目目录：收录 agents、MCP servers、RAG 框架、AI 运行时与基础设施等项目，提供网格/热力图浏览、按类别筛选、项目详情页（含评分与 GitHub 指标）、作者页与双语（中/英）描述。评分在运行时从外部 API 获取（健康度、活跃度、社区、质量、可持续性五维，0-100）。数据以双语 Markdown + YAML frontmatter 存储，支持 JSON/CSV 导出，通过 CI 工作流每日刷新指标并自动清理已删除/归档仓库。本地以 npm 构建，部署在 Cloudflare Pages；另提供可在 AI 编码工具中安装的自然语言检索 skill。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 600+ 开源 AI 项目的人工策展与五维评分体系
- 双语（中/英）项目数据与 JSON/CSV 导出
- 每日 CI 工作流刷新 GitHub 指标并自动发起删除/改名 PR
- 提供 landscape-search skill 供 6 种 AI 编码工具内自然语言检索

## 适用场景

- 查找和筛选特定类别的开源 AI 工具与基础设施项目
- 按健康度/活跃度等维度了解项目的维护状态
- 在 AI 编码工具中用自然语言查询合适的开源 AI 框架

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L5: > A curated, scored directory of open-source AI Native projects — agents, MCP servers, RAG frameworks, AI runtimes, 
> L16: - **Scoring system** — 5-dimension evaluation (activity, community, quality, sustainability → health)
> L36: │   ├── projects/          # Bilingual markdown files (.en.md, .zh.md)

## 星数曲线

```mermaid
xychart-beta
    title "rootsongjc/ai-native-landscape 星数(近 6 点)"
    x-axis ["2026-11-13", "2026-11-18", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 39 --> 44
    line [41, 40, 41, 42, 43, 43]
```

2026-11-13 41 → 2026-12-12 43（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e75d26c03063` · [字段定义](../../DATASET.md)*
