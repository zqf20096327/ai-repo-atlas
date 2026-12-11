# frontsteplabs/ResearchScope

⭐ 113 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/frontsteplabs/ResearchScope) · [官网](https://frontsteplabs.github.io/ResearchScope/) · 组织维护

**CS 论文研究情报平台：评分排序、缺口检测与投稿推荐**

每日 GitHub Actions 管道从 arXiv、OpenAlex、ACL Anthology 等 7 个数据源抓取论文，按新近度、会议层级、录用档位、新颖性、作者声望与引用质量做多信号评分，共 340,000+ 条；同步到 Railway PostgreSQL（驱动 REST API 全文检索）与 Hugging Face 数据集。前端为 GitHub Pages 静态站，另提供 CLI 支持本地搜索、保存与缺口分析；带 JWT 用户账户、会议截止日期倒计时与基于 PDF 的论文对话（默认关闭，需配置密钥）。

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

- 340,000+ 论文按 6 类信号评分排序，覆盖 A* 会议与 20 本 Q1 期刊
- 3 层研究缺口提取与会议/期刊投稿推荐器
- pip 安装的 CLI 支持本地搜索、保存与缺口主题分析
- 论文数据集发布于 Hugging Face Hub，管道每次运行后自动更新

## 适用场景

- 按影响力排序追踪 CS/AI 领域每日新论文
- 查看各方向的会议截止日期倒计时
- 粘贴摘要获取会议与期刊投稿匹配建议
- 分析自己已保存论文中覆盖不足的研究主题

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **CS Research Intelligence Platform — 340,000+ papers, scored, ranked, and searchable.**
> L20: ResearchScope is an **open research intelligence platform** for computer science and AI. A daily GitHub Actions pip
> L88: |🤗 **LLM training data**|`papers.jsonl` + `instruct.jsonl` on HuggingFace Hub|

## 星数曲线

```mermaid
xychart-beta
    title "frontsteplabs/ResearchScope 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 112 --> 114
    line [113, 113]
```

2026-12-10 113 → 2026-12-11 113（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `87133bf22fed` · [字段定义](../../DATASET.md)*
