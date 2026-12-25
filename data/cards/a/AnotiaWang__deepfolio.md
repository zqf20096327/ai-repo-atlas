# AnotiaWang/deepfolio

⭐ 2,239 · TypeScript · 推送 2026-12-23 · [GitHub](https://github.com/AnotiaWang/deepfolio) · [官网](https://deep-research.ataw.top) · 个人维护 · 中文 README

**自托管 AI 深度研究工作台：把问题变成带引用的报告**

开源深度研究 Agent 应用：用户提出问题后，Agent 规划搜索、读取真实来源、逐词核验摘录与检索文本匹配，最终生成带引用、可检视和修订的报告。支持运行中排队指令转向、报告版本管理（v1→v2 高亮变更）、研究过程节点图，以及 KPI 卡、对比表、SVG 图表等生成式 UI。提供 Client Mode（静态站点、浏览器内配置 API）与 Server Mode（Nuxt/Nitro 无状态服务、SSE 流式、SSRF 检查、并发限制与可选密码保护）两种部署方式，Docker 镜像可直接运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自适应深度的自主 Agent：可分支并行搜索、暂停澄清（ask_user）、每任务重写一次失效查询
- 报告版本化修订与排队转向（Queued Steering），研究中可追加/修改指令
- 生成式 UI：流式渲染对比表、SVG 图表、时间线与实体卡片，导出保留 GFM 表格与引用
- 双部署模式：静态 Client Mode 与带 SSRF 防护/密码保护的 Server Mode

## 适用场景

- 就一个问题生成带可核查引用的对比研究报告
- 研究中途缩小范围或指定优先来源
- 在本地用 Ollama 等自托管端点运行研究流程
- 对报告某一部分要求补充证据并保留历史版本

## 场景标签

`RAG` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L3: **DeepFolio** _(formerly Deep Research Web UI)_ — **Open-source Deep Research Workbench**. Ask a question, steer the
> L27: - **An autonomous agent that adapts its depth.** A straightforward lookup starts with one focused query and wraps u
> L99: |AI|OpenAI-compatible endpoints (`openai-compatible`), including ApiSmart via a custom API base; SiliconFlow (`sili

## 星数曲线

```mermaid
xychart-beta
    title "AnotiaWang/deepfolio 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2231 --> 2240
    line [2232, 2233, 2235, 2236, 2235, 2236, 2237, 2238, 2237, 2239]
```

2026-12-04 2,232 → 2026-12-25 2,239（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `6a23c6ca899a` · [字段定义](../../DATASET.md)*
