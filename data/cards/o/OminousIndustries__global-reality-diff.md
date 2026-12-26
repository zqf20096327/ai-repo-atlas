# OminousIndustries/global-reality-diff

⭐ 10 · Python · 推送 2026-12-15 · [GitHub](https://github.com/OminousIndustries/global-reality-diff) · 个人维护

**跨国比较同一搜索结果差异的交互式地球仪表盘**

基于 FastAPI 与 D3 的单用户本地 Web 应用：对同一查询从多个国家发起搜索，抓取各国排名页面、页面文本与截图，交给配置的本地或远程 LLM 分析，在交互式地球仪上呈现分歧分数、共识主题与区域盲点。默认演示模式离线运行（含样例页面与分析），无需 API key、GPU 或模型下载；接真实搜索需配置 Oxylabs Web API key，接 AI 分析需一个 OpenAI 兼容的模型服务器（Stage 3 需视觉模型）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四阶段证据管线：Baseline / Geo-Search / Deep Markdown / Vision + 截图
- 默认离线演示模式，无需 API key、GPU 或模型下载
- 0–100 分歧分数量表（共识/区域偏移/重大分裂）与共识主题、盲点清单
- 通过 SSE 流式输出，浏览器端 D3 + TopoJSON 无需 JS 构建步骤

## 适用场景

- 对比同一查询在美/德/日/澳/巴西的搜索结果覆盖差异
- 本地接 Ollama 模型离线分析样例搜索数据
- 接 Oxylabs API 对真实网络做跨国检索并生成结构化报告

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: **What changes when you search for the same thing from five countries?** Compare which pages rank, how local coverag
> L35: 1. Start an OpenAI-compatible model server. In **Settings**, enter its `LOCAL_LLM_BASE_URL` and the exact `LOCAL_LL
> L61: |0 · Baseline|One local DuckDuckGo search and direct page requests|Text|

## 星数曲线

```mermaid
xychart-beta
    title "OminousIndustries/global-reality-diff 星数(近 5 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-26"]
    y-axis "stars" 4 --> 11
    line [5, 7, 9, 10, 10]
```

2026-12-17 5 → 2026-12-26 10（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `2bdde0643a2b` · [字段定义](../../DATASET.md)*
