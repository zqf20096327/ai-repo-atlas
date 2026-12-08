# zhangliang605/latest_arxiv_analyze_ai

⭐ 33 · Python · Apache-2.0 · 推送 2026-11-09 · [GitHub](https://github.com/zhangliang605/latest_arxiv_analyze_ai) · 个人维护

**每日 LLM 解析 600+ 篇 arXiv 论文的自动摘要源**

该项目每日抓取 arXiv 最新论文，按子领域（cs.AI、cs.CL、cs.CV、cs.LG、cs.SE 等）分类后用 LLM 提取 background、innovation、conclusion 三项内容，以 markdown 与 RSS/ATOM 文件每日导出。用户可直接订阅提供的 RSS/ATOM 源获取每日结果，也可将仓库导入 Zotero 管理文献，或 fork 仓库在本地或 GitHub Actions 上自行运行分析流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每日抓取并用 LLM 提取论文的背景/创新点/结论
- 以 markdown 与 RSS/ATOM 文件每日导出
- 支持 fork 后在本地或 GitHub Actions 自动运行
- 提供可直接订阅的 RSS/ATOM 源

## 适用场景

- 订阅 RSS 每日跟踪 AI 领域最新论文要点
- 将论文摘要导入 Zotero 管理参考文献
- fork 后定制自己关注方向的每日论文分析

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L12: ** 600+ papers ** analyzed by ** LLM ** every day!
> L14: The latest arXiv papers will be crawled and analyzed by topic (e.g., `cs.AI`, `cs.CL`, `cs.CV`, `cs.LG`, `cs.SE`, e

## 星数曲线

```mermaid
xychart-beta
    title "zhangliang605/latest_arxiv_analyze_ai 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-12-08"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-11-08 33 → 2026-12-08 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `d26264c785ba` · [字段定义](../../DATASET.md)*
