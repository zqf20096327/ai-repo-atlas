# unytics/bi-components

⭐ 14 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/unytics/bi-components) · [官网](https://unytics.io/bi-components/) · 组织维护

**让应用、开发者和 LLM 以 HTML 标签写嵌入式仪表盘的组件库**

BI Components 是一组仪表盘 HTML 标签（`<score-card>`、`<bar-chart>` 等 28 个标签），嵌入在已有应用（Streamlit、内部门户、Claude/ChatGPT 的 MCP Apps）中运行，而非独立 BI 工具。每个标签以业务名提问，由用户自带的引擎（浏览器内 DuckDB-WASM、自有服务器、Supabase/Cube 等托管引擎）执行查询并应用查看者权限。为 LLM 提供带校验器回环的密封沙箱，模型输出只能请求数值。同一页面可经 output 标签渲染为邮件、Teams/Slack 卡片、Excel 或图片。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 28 个仪表盘 HTML 标签，由开发者、应用或 LLM 书写
- 密封沙箱内运行 LLM 写入的标签，校验错误回传给模型
- 自带引擎接入：DuckDB-WASM 浏览器内查询、自有 API、Supabase/Cube
- 同一页面可输出为邮件、Slack/Teams 卡片、Excel、PNG

## 适用场景

- 在现有业务应用或内部门户中嵌入仪表盘
- 让 LLM 通过密封沙箱生成只能查询数值的仪表盘
- 用 DuckDB-WASM 对 CSV/Parquet 文件做无服务器查询展示
- 将仪表盘定时渲染为邮件或 Slack 卡片发送

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: **BI Components** are HTML tags for dashboards (`<score-card>`, `<bar-chart>`, `<data-table>`…) that your apps, you
> L13: It is not a BI tool. It puts dashboards **inside the apps you already have**: Streamlit, an internal portal, a busi
> L16: - **Made for LLMs.** 28 tags a model writes well, a validator whose errors go back to the model, and a sealed frame

## 星数曲线

```mermaid
xychart-beta
    title "unytics/bi-components 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-30"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-04 13 → 2026-12-30 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3d5f7af7ee99` · [字段定义](../../DATASET.md)*
