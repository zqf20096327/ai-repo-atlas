# xiaofengShi/SPAR

⭐ 30 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/xiaofengShi/SPAR) · [官网](https://arxiv.org/abs/2507.15245) · 个人维护 · 中文 README

**多智能体学术论文检索框架，含 SPARBench 评测数据集**

SPAR 是一个基于 LLM 多智能体的学术检索框架，机制包括 RefChain 查询分解、查询演化、引用网络探索与多层重排序；配套 SPARBench 数据集提供专家标注的相关性标签用于系统评测。面向需要学术文献检索与检索方法评测的研究者。安装通过 pip 安装 requirements 后配置 API key 或本地模型运行，可选下载 Hugging Face 上的 403 MB 学者元数据 SQLite 缓存加速，可选安装 Graphviz 可视化检索树。提供 Web 界面与服务脚本两种运行方式，MIT 许可，由 BAAI 的 Xiaofeng Shi 维护。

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

- RefChain 查询分解 + 查询演化 + 引用感知探索 + 重排序的检索流水线
- SPARBench 专家标注相关性标签数据集用于评测
- 可选本地 SQLite 元数据缓存（112,581 条记录）加速检索
- Web 界面支持实时结果与检索树可视化、JSON 导出

## 适用场景

- 学术论文检索：多源（ArXiv/OpenAlex/PubMed）搜索与引用网络追踪
- 对学术检索系统做系统化评测（SPARBench 基准）
- 可视化检索过程树图用于分析检索策略

## 场景标签

`多智能体` `模型评测` `RAG` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L11: SPAR is a multi-agent scholarly retrieval framework that combines RefChain-based
> L13: re-ranking. The accompanying **SPARBench** dataset provides expert-annotated
> L39:  - For local models, refer to `local_request_v2.py` to configure `MODEL_CONFIGS`

## 星数曲线

```mermaid
xychart-beta
    title "xiaofengShi/SPAR 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-19"]
    y-axis "stars" 27 --> 31
    line [28, 29, 28, 29, 30, 30]
```

2026-11-20 28 → 2026-12-19 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `11aed94f7837` · [字段定义](../../DATASET.md)*
