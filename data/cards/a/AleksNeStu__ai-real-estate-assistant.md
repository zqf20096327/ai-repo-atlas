# AleksNeStu/ai-real-estate-assistant

⭐ 335 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/AleksNeStu/ai-real-estate-assistant) · [官网](https://demo.propvectorai.com) · 个人维护

**面向波兰小型房产中介的开源 AI 房产搜索与价格分析工具**

为波兰小型房产中介设计的自托管应用：输入一句话即可语义搜索房源并在地图上显示匹配项，同时给出基于官方公证成交登记的可比成交价分析（最多 20 条可比记录，中位单价×面积的可解释估算，PDF 报告）。技术栈为 FastAPI + Next.js + ChromaDB，采用 RAG + 混合检索（MMR 重排）与查询复杂度分类路由，聊天接入 19 个 LLM 提供商并带自动回退链。项目给出在 25,297 条成交上的中位误差 15.8%，并声明不构成持牌估价。支持 10 种语言、8 种部署目标。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言搜索：句子自动抽取过滤器，ChromaDB 混合检索 + MMR 重排
- 19 个 LLM 提供商多路由与自动回退，按请求头/参数切换模型
- 价格分析列出每条可比成交，估算过程可由用户复算
- 5 个只读 WebMCP 工具与 mortgage/ROI/TCO 等计算器工具链

## 适用场景

- 给卖方生成可复算的成交价对比 PDF 报告
- 用一句话帮客户找房源并看地图上的价格
- 自托管部署，数据留在自己服务器上

## 场景标签

`聊天机器人` `RAG` `语义搜索` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: For small estate agencies in Poland, open source. Name a flat, and it takes the
> L20: Around it: an agent's workspace, a search that takes a sentence
> L118: 2. **Hybrid RAG + vector search** — a query-complexity classifier routes

## 星数曲线

```mermaid
xychart-beta
    title "AleksNeStu/ai-real-estate-assistant 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-18", "2026-12-21", "2026-12-28"]
    y-axis "stars" 326 --> 336
    line [327, 330, 331, 332, 334, 335, 335]
```

2026-11-29 327 → 2026-12-28 335（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `05e6657a9840` · [字段定义](../../DATASET.md)*
