# AleksNeStu/ai-real-estate-assistant

⭐ 335 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/AleksNeStu/ai-real-estate-assistant) · [官网](https://demo.propvectorai.com) · 个人维护

**波兰小型房产中介的自然语言找房与房价分析工具**

面向波兰小型房产中介的开源应用：输入一句话描述房源，检索最相似的已登记成交（最多 20 条）并显示在地图上，以每平米中位价乘面积给出可复算的参考价，输出 PDF 报告或链接。采用 RAG + 向量检索（ChromaDB + MMR 重排），支持 19 个 LLM 提供商与自动回退链，含房贷计算、ROI 等工具集。技术栈为 FastAPI + Next.js + PostgreSQL/SQLite，MIT 许可，Docker 自托管，支持 10 种语言。README 声明 141/380 个县的数据缺城镇字段无法分析。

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

- 自然语言找房：句子转过滤器，混合语义 + 关键词检索，结果带地图
- 19 个 LLM 提供商，支持 Ollama 本地运行与 OpenAI 兼容运行时
- 价格分析基于官方公证成交登记，误差经 25,297 条成交测量
- 8 种部署目标：VPS、Docker Compose、Railway、Fly.io、Cloud Run、Vercel、Kubernetes 等

## 适用场景

- 为挂牌房源生成带可比成交清单的 PDF 价格分析报告
- 一句话搜索符合条件（如克拉科夫两居室 50 万以下）的房源
- 在聊天中调用房贷、租买对比、ROI 等计算工具
- 自托管部署并接入自己的房源数据表（xlsx/csv）

## 场景标签

`AI 助手` `聊天机器人` `RAG` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L20: Around it: an agent's workspace, a search that takes a sentence
> L21: (*"2-bedroom apartment in Kraków under 500k"*), a chat with `19` LLM providers

## 星数曲线

```mermaid
xychart-beta
    title "AleksNeStu/ai-real-estate-assistant 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-18", "2026-12-21", "2026-12-26"]
    y-axis "stars" 325 --> 336
    line [326, 327, 330, 331, 332, 334, 335, 335]
```

2026-11-27 326 → 2026-12-26 335（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `26480e1ec415` · [字段定义](../../DATASET.md)*
