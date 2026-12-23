# johnlaff/incident-sense

⭐ 11 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/johnlaff/incident-sense) · [官网](https://incident-sense.joaoaraxaiba.workers.dev) · 个人维护

**IT 运维 AI 副驾演示：变更打分、带引用的 RAG 工单建议与重复故障聚类**

面向 IT 运维场景的演示工作台，基于合成银行数据（431 个事故、18 个变更、10 个问题）复现两篇参考研究：部署前由 LLM 作为裁判按 7 个字段对变更请求逐项打分并检查一致性；部署后对每个事故走七步 RAG 管道（摘要→嵌入→三层检索→LLM 后过滤→带引用建议），每条引用经上下文核验；另用 HDBSCAN/UMAP 离线聚类揭示重复故障。前端 Next.js、后端 FastAPI，数据与向量已提交仓库，无 API key 时导航仍可离线使用，AI 路由返回 503。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM-as-judge 对变更逐字段打分，均分达 8.0 后再做跨字段一致性检查，后端返回唯一 decision 字段
- 七步 RAG 管道：text-embedding-3-large 嵌入、余弦阈值 0.8、LLM 后过滤，引用的 INC/PRB 编号逐一核验
- HDBSCAN+UMAP 重复故障聚类结果预计算并随仓库提交
- 模型请求按访客/网络/每日限额，文本长度上限与 64KB 请求体限制

## 适用场景

- 课堂或演示中展示 AIOps 的完整流程（含逐步讲解的课堂模式）
- 参考事故分析管道在自己的 ITSM 数据上做原型
- 了解带引用核验的 RAG 实现方式

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: **Estação de trabalho ITSM com uma IA que mostra o trabalho: dá nota aos pedidos de mudança antes do deploy, sugere 
> L147: RAG (_Retrieval-Augmented Generation_) significa que a IA não inventa a
> L196: |**IA**|OpenRouter com uma chave: `openai/text-embedding-3-large` (embeddings) e Claude Haiku 5.5 (padrão), GPT-6 

## 星数曲线

```mermaid
xychart-beta
    title "johnlaff/incident-sense 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-23"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-14 11 → 2026-12-23 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `18fb52a2363f` · [字段定义](../../DATASET.md)*
