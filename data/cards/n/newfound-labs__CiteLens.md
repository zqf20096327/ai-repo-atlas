# newfound-labs/CiteLens

⭐ 23 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/newfound-labs/CiteLens) · [官网](https://newfound-labs.github.io/CiteLens/) · 组织维护

**给研究者排序引用论文：按影响力与相关性打分并解释**

输入任意论文标识（arXiv ID/DOI/标题/Semantic Scholar URL），从 Semantic Scholar、OpenAlex、arXiv 三个开放 API 获取引用数据，对每篇引用论文计算 Impact(45%)/Network(25%)/Relevance(20%)/Context(10%) 四信号加权分，信号缺失时权重重归一化，并给出每条结果的英文解释。前端 React + TypeScript，后端 FastAPI + Python，部署于 GitHub Pages 与 Railway；提供引文图可视化、时间线、BibTeX/CSV 导出与本地搜索历史，演示模式无需 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四信号加权评分（Impact/Network/Relevance/Context）并输出逐条解释
- 引用网络 PageRank 与语义相似度结合，非按引用数排序
- 支持力导向引用图、年度时间线与四种排序模式
- 一键导出 BibTeX/CSV，结果卡可复制 APA 引文

## 适用场景

- 综述写作时从数百篇引用文献中筛出值得精读的论文
- 评估自己论文被后续工作使用的方式与影响面
- 按年份区间与相关性分数过滤引用文献并导出引文列表

## 场景标签

`推荐系统` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L40: |**Relevance**|20%|Semantic similarity to the seed paper (title + abstract)|
> L44: FinalScore = 0.45 × Impact + 0.25 × Network + 0.20 × Relevance + 0.10 × Context

## 星数曲线

```mermaid
xychart-beta
    title "newfound-labs/CiteLens 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-20"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-12-13 23 → 2026-12-20 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `8df7b6741b2c` · [字段定义](../../DATASET.md)*
