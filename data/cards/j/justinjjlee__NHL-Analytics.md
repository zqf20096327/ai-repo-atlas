# justinjjlee/NHL-Analytics

⭐ 33 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/justinjjlee/NHL-Analytics) · 个人维护

**NHL 冰球数据的端到端分析平台与公开数据湖仓**

围绕 NHL 数据构建的分析平台：通过 GitHub Actions 定时抓取 NHL API，清洗后以 Parquet 同步至 Hugging Face Datasets，形成 2013–2026+ 多赛季面板数据集（比分、赔率、逐回合事件等）；在 Databricks 上运行分布式 ML 管线，训练 PyTorch 状态空间模型与 Kalman 滤波，并以 Streamlit 仪表盘在 Hugging Face Spaces 上流式展示。技术栈含 Python 3.13、Julia、DuckDB；分析文章发布于 Substack。支持本地运行（uv/pip 依赖安装或 Docker 容器，端口 1901）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GitHub Actions 每日自动抓取 NHL API 并同步 Parquet 至 Hugging Face
- 公开湖仓数据集覆盖比分、博彩赔率、逐回合事件与身体冲撞序列（2013–2026+）
- PyTorch 状态空间模型与 Kalman 滤波建模 momentum 效应
- Streamlit 仪表盘提供预编译数据集或流式数据两种运行方式

## 适用场景

- 研究冰球比赛战术行为与身体冲撞的 momentum 效应
- 分析球员选秀生涯轨迹与 NCAA 新秀进展
- 评估博彩赔率效率与 Pythagorean/Corsi/Elo 指标
- 本地启动仪表盘浏览历史赛季数据

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L12: **NHL Analytics (Rinklytics)** is an end-to-end sports analytics platform and public open-data lakehouse. It collec
> L33: |**Big Data Engineering**|**Databricks Workspaces**|Distributed compute and ML pipelines for processing multi-milli
> L43: |**Machine Learning & Modeling**|PyTorch (State-Space Models & Kalman Filtering), SciPy, Scikit-learn|

## 星数曲线

```mermaid
xychart-beta
    title "justinjjlee/NHL-Analytics 星数(近 5 点)"
    x-axis ["2026-11-13", "2026-11-18", "2026-11-20", "2026-12-10", "2026-12-12"]
    y-axis "stars" 29 --> 34
    line [30, 31, 32, 33, 33]
```

2026-11-13 30 → 2026-12-12 33（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `2b3ec0a7612e` · [字段定义](../../DATASET.md)*
