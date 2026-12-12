# AIAnytime/agent-browser

⭐ 24 · TypeScript · 推送 2026-12-01 · [GitHub](https://github.com/AIAnytime/agent-browser) · 个人维护

**内置 AI 助手的桌面浏览器：问答与操作网页内容**

基于 Tauri + React + Rust 的桌面应用，内嵌浏览器窗口并配有侧边栏 AI 助手。用户浏览网页时可就当前页面提问，助手通过 ReAct 模式逐步推理并调用 DOM 工具（搜索内容、点击按钮、抓取表格、提取价格、跳转 URL）完成页面交互与信息提取。需自行配置 OpenAI API Key，通过 npm 与 Tauri CLI 从源码运行或构建。README 未提及数据持久化、扩展机制等浏览器常规能力。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ReAct（推理+行动）模式的 agent 实现
- 5 个 DOM 交互工具：search_dom/click_button/scrape_table/extract_prices/navigate_to
- Tauri IPC 连接 React UI、Rust 后端与 Node.js agent 三层
- 右键选中文字可直接提问

## 适用场景

- 浏览网页时向 AI 提问页面内容
- 让 agent 自动抓取页面表格与价格信息
- 通过对话让 AI 代为点击按钮、跳转页面

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: A powerful browser assistant with embedded AI capabilities. This project combines a React frontend, Tauri Rust backe
> L124: |UI Shell|**Tauri + React**|Browser window and interface|
> L126: |Agent|**Node.js + OpenAI API**|ReAct agent implementation|

## 星数曲线

```mermaid
xychart-beta
    title "AIAnytime/agent-browser 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-12"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-12-03 24 → 2026-12-12 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `9c976ecee25e` · [字段定义](../../DATASET.md)*
