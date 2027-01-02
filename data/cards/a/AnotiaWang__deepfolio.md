# AnotiaWang/deepfolio

⭐ 2,240 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/AnotiaWang/deepfolio) · [官网](https://deep-research.ataw.top) · 个人维护

**自托管深度研究 agent：把问题变成带引用的报告**

开源 Deep Research 工作台：用户提问后自主规划检索、读取真实网页来源、逐字核对摘录并生成可溯源的引用报告。支持运行中排队干预指令、报告版本化对比与修订、生成式 UI（图表/对比表）、研究过程节点图。提供 Client Mode（纯静态、浏览器内配置 API）与 Server Mode（Nuxt/Nitro 无状态服务、SSE 流式、SSRF 检查、密码保护）两种部署，支持 Docker 一键运行与源码构建，历史存于浏览器 IndexedDB。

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

- 自主 agent 按证据充分度调整检索深度，支持澄清提问与查询重写
- 运行中排队转向指令，报告版本化修订并高亮变更块
- 摘录与检索文本逐字匹配，引用可查看来源、检索时间与上下文
- Client/Server 两种部署模式，Docker 镜像与源码构建均支持

## 适用场景

- 自托管个人深度研究工具，产出可核查的引用报告
- 对比政策、费用等多来源信息并生成结构化报告
- 研究过程中动态调整方向并保留已验证证据

## 场景标签

`RAG` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L3: **DeepFolio** _(formerly Deep Research Web UI)_ — **Open-source Deep Research Workbench**. Ask a question, steer the
> L27: - **An autonomous agent that adapts its depth.** A straightforward lookup starts with one focused query and wraps u
> L99: |AI|OpenAI-compatible endpoints (`openai-compatible`), including ApiSmart via a custom API base; SiliconFlow (`sili

## 星数曲线

```mermaid
xychart-beta
    title "AnotiaWang/deepfolio 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2231 --> 2241
    line [2232, 2233, 2235, 2236, 2235, 2236, 2237, 2238, 2237, 2239, 2240, 2240]
```

2026-12-04 2,232 → 2027-01-02 2,240（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `dc86928b5dc3` · [字段定义](../../DATASET.md)*
