# AnotiaWang/deepfolio

⭐ 2,233 · TypeScript · 推送 2026-12-04 · [GitHub](https://github.com/AnotiaWang/deepfolio) · [官网](https://deep-research.ataw.top) · 个人维护

**自托管深度研究 agent：把问题变成带引用的报告**

开源的深度研究工作台：用户提出问题后，agent 规划搜索、并行分支检索、读取关键页面、逐字核对摘录并生成可检查、可修订的带引用报告。支持运行中排队指令干预（Queued Steering）、报告版本化（v1→v2 高亮变更块）、研究过程节点图、生成式 UI 图表渲染。提供 Client Mode（静态站点、浏览器直连提供商）与 Server Mode（Nuxt/Nitro 无状态服务、环境变量管理密钥、SSRF 检查、密码保护）两种部署方式，Docker 镜像与源码构建均可用。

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

- 自适应深度的自主 agent：简单问题单查询收束，复杂问题并行搜索并全文阅读
- 运行中排队指令干预与报告版本化修订，可回退旧版本
- 引用可展开查看来源、检索时间与逐字匹配摘录
- Client/Server 双部署模式，支持 JSON 备份与 V1 历史迁移

## 适用场景

- 把一个研究问题变成带引用、可核查的报告
- 研究过程中随时插话缩小范围或指定来源
- 对已生成报告的特定区块要求补充证据并修订

## 场景标签

`科研工具` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **DeepFolio** _(formerly Deep Research Web UI)_ — **Open-source Deep Research Workbench**. Ask a question, steer the
> L93: |AI|OpenAI-compatible endpoints (`openai-compatible`), including ApiSmart via a custom API base; SiliconFlow (`sili
> L25: - **Two deployment modes, one research workflow.** Client Mode runs from a static site and keeps API configuration 

## 星数曲线

```mermaid
xychart-beta
    title "AnotiaWang/deepfolio 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-08"]
    y-axis "stars" 2231 --> 2234
    line [2232, 2233, 2233]
```

2026-12-04 2,232 → 2026-12-08 2,233（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `6e6518d551a4` · [字段定义](../../DATASET.md)*
