# TanayHingane/nutrigenius-recsys

⭐ 102 · Python · 推送 2026-12-02 · [GitHub](https://github.com/TanayHingane/nutrigenius-recsys) · [官网](https://nutrigenius-recsys.onrender.com) · 个人维护

**印度食谱搜索基准：对比关键词、TF-IDF 与 MiniLM 排序**

一个可复现的印度食谱搜索基准项目，在 96 条食谱、70 条人工标注查询上比较关键词重合、TF-IDF 与 MiniLM 三种排序方法（40 条留出集测试）。提供 FastAPI 后端与 Next.js 前端组成的在线演示，可在关键词与 TF-IDF 之间切换；MiniLM 通过 FastEmbed 加载，仅在离线复现命令中使用，CPU 单线程 ONNX 运行。附 git clone + venv 复现流程、Dockerfile 与 render.yaml 部署配置、GitHub Actions 测试。作者自述数据集与标注为演示用途，规模较小。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 96 条食谱、70 条人工标注查询，40 条留出集基准，含 Precision@5/Recall@5 与耗时指标
- 三种排序方法统一在相同语料上评测：关键词重合、TF-IDF 余弦、MiniLM 嵌入余弦
- FastAPI + Next.js 在线演示，可在词法方法间切换
- 提供 Dockerfile、render.yaml 与 GitHub Actions 自动化测试

## 适用场景

- 复现语义搜索与词法检索在小型标注集上的对比结果
- 为食谱/菜谱搜索应用提供检索排序参考实现
- 作为信息检索基准的教学与实验 fixture

## 场景标签

`模型评测` `语义搜索` `推荐系统` · 领域:评测与运维

## 证据(README 行号)

> L5: Can a search engine find **samosa** from “a crispy snack shaped like a triangle”? On this query, MiniLM ranked it fi
> L39: All three methods rank the same recipe titles and descriptions. Keyword overlap counts shared unique tokens. TF-IDF
> L43: The recipe descriptions and query labels were written for this demo. Query texts are disjoint between splits, and b

## 星数曲线

```mermaid
xychart-beta
    title "TanayHingane/nutrigenius-recsys 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 28 --> 100
    line [34, 47, 49, 53, 57, 60, 61, 62, 60, 63, 69, 72, 71, 72, 73, 74, 83, 94, 94]
```

2026-12-04 34 → 2027-01-02 94（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `d81668fe14eb` · [字段定义](../../DATASET.md)*
