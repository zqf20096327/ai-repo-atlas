# AnotiaWang/deepfolio

⭐ 2,233 · TypeScript · 推送 2026-12-11 · [GitHub](https://github.com/AnotiaWang/deepfolio) · [官网](https://deep-research.ataw.top) · 个人维护

**自托管的 AI 深度研究 agent：把问题变成带引用的报告**

DeepFolio 是一个开源深度研究工作台：输入问题后由自主 agent 规划搜索、读取真实来源、逐词核验摘录并生成可引用报告。运行中可排队插入指令（steering）、按检查点调整方向，报告带版本管理（v1→v2 高亮变更块）与证据抽屉，支持生成式 UI（KPI 卡、对比表、SVG 图表）。提供 Client Mode（静态托管，API 配置在浏览器）与 Server Mode（Nuxt/Nitro 无状态服务，含 SSRF 检查、并发限制与密码保护）两种部署模式，支持 Docker 部署与多 AI/搜索 provider 接入，界面有中英等 4 种语言。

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

- 自适应深度的自主研究 agent：并行分支搜索、ask_user 澄清、查询重写与共享预算
- 运行中排队指令（Queued Steering）与版本化报告（变更块高亮、可回退）
- 生成式 UI：KPI 卡、可排序对比表、SVG 图表随响应流式渲染，导出保留 GFM 表格
- 双部署模式：静态 Client Mode 直连 provider，Server Mode 提供 SSRF 防护与并发限制

## 适用场景

- 对比不同政策的最新规则和费用并生成带引用的报告
- 研究过程中随时收窄范围或指定来源
- 团队自托管部署并集中管理 API 凭据

## 场景标签

`RAG` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L3: **DeepFolio** _(formerly Deep Research Web UI)_ — **Open-source Deep Research Workbench**. Ask a question, steer the
> L21: - **An autonomous agent that adapts its depth.** A straightforward lookup starts with one focused query and wraps u
> L93: |AI|OpenAI-compatible endpoints (`openai-compatible`), including ApiSmart via a custom API base; SiliconFlow (`sili

## 星数曲线

```mermaid
xychart-beta
    title "AnotiaWang/deepfolio 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-12"]
    y-axis "stars" 2231 --> 2234
    line [2232, 2233, 2233]
```

2026-12-04 2,232 → 2026-12-12 2,233（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `bac5266a1ac7` · [字段定义](../../DATASET.md)*
