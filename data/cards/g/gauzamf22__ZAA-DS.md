# gauzamf22/ZAA-DS

⭐ 5 · Jupyter Notebook · MIT · 推送 2026-12-31 · [GitHub](https://github.com/gauzamf22/ZAA-DS) · [官网](https://zaa-ds.vercel.app) · 个人维护

**印尼语开源数据科学学习平台，覆盖入门到进阶**

一个自称对标 Kaggle 的开源数据科学学习 Workbench，以印尼语组织 57 周课程、38 个交互式 notebook、470 道即时判分 quiz、21 个数据集、SQL 自动判题、算法百科与公式表。运行形态为 Next.js 前端 + FastAPI 后端（IPython Kernel、SQLite/DuckDB），支持浏览器直用、GHCR Docker 镜像、Docker Compose 本地部署（含 RTX GPU）与本地 Python 环境，另带 WhatsApp 学习提醒/AI Tutor 机器人。AI Tutor 采用五层回退路由，在所有外部 LLM 不可用时回退到本地知识库摘要。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 57 周结构化课程（15 个月）与 38 个交互式 notebook
- 五层 AI Tutor 免费路由（Groq/Cerebras/Gemini 等 API key 可选，OVHcloud/Pollinations 免 key）
- SQL Studio：SQLite 与 DuckDB OLAP，30 道 SQL 自动判题
- 支持浏览器 WASM（Pyodide）回退的混合三层架构

## 适用场景

- 从零开始按周计划学习数据科学与机器学习
- 在浏览器或本地 Docker 中练习 SQL、表格 ML 与大数据处理
- 搭建个人 WhatsApp 学习提醒与 AI 答疑机器人
- 查阅算法百科、公式表与参考仓库清单

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L6: *Platform Open Source Belajar Data Science, SQL, Big Data, Tabular ML, PCD, Computer Vision, Deep Learning, LLM/RAG,
> L31: Banyak pemula bingung saat belajar Data Science dan AI karena materi tersebar di puluhan tempat, tidak urut, tidak 
> L33: * **57 Pertemuan Terstruktur (15 Bulan)** dari nol Python sampai spesialisasi Tabular Grandmaster, Pengolahan Citra

## 星数曲线

```mermaid
xychart-beta
    title "gauzamf22/ZAA-DS 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-31 5 → 2027-01-02 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5095b3885e72` · [字段定义](../../DATASET.md)*
