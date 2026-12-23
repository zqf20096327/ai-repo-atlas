# AnotiaWang/deepfolio

⭐ 2,238 · TypeScript · 推送 2026-12-16 · [GitHub](https://github.com/AnotiaWang/deepfolio) · [官网](https://deep-research.ataw.top) · 个人维护 · 中文 README

**自托管的深度研究 Agent：把问题变成带引用的报告**

以 Web 界面提供的深度研究工作台：输入问题后由 Agent 规划搜索、读取网页、逐字核对摘录与检索文本，生成可检视、可修订的带引用报告。支持运行中排队调整指令、报告版本切换与高亮变更块、研究过程节点图、生成式 UI（KPI 卡片/对比表/图表）。提供 Client Mode（静态部署，浏览器直连服务）与 Server Mode（Nuxt/Nitro 服务，SSRF 校验、并发限制、可选密码保护）两种部署方式，历史存于浏览器 IndexedDB。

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

- 自适应深度的自主 Agent：澄清提问、相关性检查、查询重写与并行搜索
- 引用可溯源：点击引用查看来源、检索时间与逐字匹配摘录
- 报告版本化（v1→v2 高亮变更块）与运行中排队指令
- 双部署模式：静态 Client Mode 与带 SSRF 防护的 Server Mode

## 适用场景

- 对一个问题做多来源调研并生成带引用的报告
- 研究过程中随时补充或修改指令、要求核实特定数据
- 自托管部署并用自己的各家 API key 使用
- 导出含图表数据的 Markdown 报告或打印为 PDF

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **DeepFolio** _(formerly Deep Research Web UI)_ — **Open-source Deep Research Workbench**. Ask a question, steer the
> L27: - **An autonomous agent that adapts its depth.** A straightforward lookup starts with one focused query and wraps u
> L31: - **Two deployment modes, one research workflow.** Client Mode runs from a static site and keeps API configuration 

## 星数曲线

```mermaid
xychart-beta
    title "AnotiaWang/deepfolio 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2231 --> 2239
    line [2232, 2233, 2235, 2236, 2235, 2236, 2237, 2238]
```

2026-12-04 2,232 → 2026-12-23 2,238（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `504b14c1c469` · [字段定义](../../DATASET.md)*
