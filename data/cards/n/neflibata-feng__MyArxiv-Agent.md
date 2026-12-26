# neflibata-feng/MyArxiv-Agent

⭐ 119 · Python · Apache-2.0 · 推送 2026-11-03 · [GitHub](https://github.com/neflibata-feng/MyArxiv-Agent) · [官网](https://myarxiv.2006.site) · 个人维护 · 中文 README

**arXiv 论文个人知识空间：抓取筛选归档并提供研究 Agent 问答综述**

基于 GitHub 模板仓库的 arXiv 论文个人知识空间：定时抓取 arXiv API 论文入 SQLite 数据库与 Inbox，人工勾选后自动归档并生成笔记与目录，可发布网页客户端通过 PAT 连接仓库。研究助手在 GitHub Actions 中运行，支持基于反馈排序的论文推荐（不训练模型）、本地资料与 arXiv 在线检索的研究问答、引用须来自本次检索的综述草稿，任务有 token 预算与 25 分钟时限。模型密钥存于 GitHub Secrets。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GitHub Actions 定时抓取 arXiv 论文，SQLite 保存完整状态
- 研究 Agent 支持论文推荐、资料检索、研究问答与综述草稿
- 网页客户端通过 GitHub PAT 连接私有/公开仓库，笔记经 PR 保存
- 综述引用须来自本次检索，预算与用量由供应商统计控制

## 适用场景

- 长期跟踪自己关注领域的 arXiv 新论文并归档笔记
- 输入研究问题让 Agent 检索本地笔记与 arXiv 并生成综述草稿
- 通过反馈排序获得个性化论文推荐

## 场景标签

`知识库管理` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L6: 由 @neflibata-feng 开发的开源 arXiv 论文个人知识空间：抓取、筛选和归档论文，管理阅读笔记，并通过完整的研究 Agent 完成个性化推荐、资料检索、研究问答和综述草稿。
> L119: 研究助手在 GitHub Actions 中执行任务，网页用于配置、发起研究和查看结果。支持基于兴趣与可撤销反馈的论文推荐、本地资料与 arXiv 检索、研究问答、结构化综述，以及确认后创建笔记 PR。

## 星数曲线

```mermaid
xychart-beta
    title "neflibata-feng/MyArxiv-Agent 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-12-23", "2026-12-26"]
    y-axis "stars" 118 --> 126
    line [125, 119, 119]
```

2026-10-18 125 → 2026-12-26 119（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `05e65b966978` · [字段定义](../../DATASET.md)*
