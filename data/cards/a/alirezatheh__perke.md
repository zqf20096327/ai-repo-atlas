# alirezatheh/perke

⭐ 77 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/alirezatheh/perke) · [官网](https://perke-demo.streamlit.app) · 个人维护

**给波斯语文本做无监督关键词抽取并生成 RTL 可视化的 Python 工具包**

perke 是面向波斯语的无监督图模型关键短语抽取工具包，实现 TextRank、SingleRank、TopicRank、PositionRank、MultipartiteRank 五种模型，采用 Clean Architecture + CQRS 管线组织代码。按需从 Hugging Face Hub 下载 Hazm POS 标注模型缓存到本地目录。提供一次调用与经典分步两种 API、Typer CLI，以及六个原生波斯语 RTL 可视化函数，支持明暗主题并导出 png/svg/pdf。安装仅支持 Python 3.12–3.13。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五种经典图模型抽取波斯语关键短语
- 六个原生波斯语 RTL 可视化工具（明暗主题，导出 png/svg/pdf）
- 按需从 Hugging Face Hub 下载 POS 标注模型并本地缓存
- 提供一次调用 API、分步 API 与 CLI

## 适用场景

- 从波斯语文档中提取关键词与关键短语
- 对多模型抽取结果做对比热力图分析
- 为波斯语文本生成 RTL 排版的可视化图表

## 场景标签

 · 领域:自然语言处理/信息抽取

## 证据(README 行号)

> L13: `perke` is an unsupervised Persian keyphrase extraction and native RTL visualization toolkit for Python. It impleme
> L18: - **Five Graph-Based Persian Extractors**: `TextRank`, `SingleRank`, `TopicRank`, `PositionRank`, and `Multipartite
> L29: pip install perke

## 星数曲线

```mermaid
xychart-beta
    title "alirezatheh/perke 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-14", "2026-12-18", "2026-12-27", "2026-12-29"]
    y-axis "stars" 73 --> 78
    line [74, 75, 76, 77, 77]
```

2026-11-30 74 → 2026-12-29 77（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f3f7732a9753` · [字段定义](../../DATASET.md)*
