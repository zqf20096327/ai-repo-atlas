# unytics/bi-components

⭐ 14 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/unytics/bi-components) · [官网](https://unytics.io/bi-components/) · 组织维护

**可嵌入的仪表盘 HTML 标签库，供 LLM 安全生成仪表盘**

BI Components 以标准 Web Components 形式提供 `<score-card>`、`<bar-chart>`、`<data-table>` 等仪表盘标签。主用途是让语言模型按系统提示词生成简短 HTML 仪表盘，应用将其置于沙框 iframe 中显示，无网络访问，且每条查询由宿主应用校验访问权限与行级安全。同一套标签也可脱离模型独立运行，用 DuckDB-WASM 在浏览器查询 Parquet/CSV/JSON 文件。无构建步骤、vanilla ES 模块实现，图表用 Apache ECharts，MIT 许可，由 Unytics 维护。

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

- 十余个声明式 HTML 标签构成模型可稳定输出的仪表盘语法
- 生成代码运行在 `iframe sandbox` 内，无网络访问，不可读取宿主页面
- 查询经宿主应用校验并应用查看者行级权限
- 支持语义层度量名或直接 SQL 表达式两种写法

## 适用场景

- 在产品内嵌 LLM 生成的用户级仪表盘并保证权限隔离
- 把静态 HTML 页面变成可交互的仪表盘，无需后端
- 为生成式 AI 应用提供受限的数据展示输出格式

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L13: 1. **Let a language model build dashboards for your users, safely.** A dashboard is a few lines of plain HTML, simp
> L47: The same components run on their own, with DuckDB-WASM querying files in the browser. No backend, no build step:

## 星数曲线

```mermaid
xychart-beta
    title "unytics/bi-components 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-26"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-04 13 → 2026-12-26 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `659e89e451f3` · [字段定义](../../DATASET.md)*
