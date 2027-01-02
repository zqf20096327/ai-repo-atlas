# webbrain-one/webbrain

⭐ 1,985 · HTML · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/webbrain-one/webbrain) · [官网](https://webbrain.one) · 组织维护 · 中文 README

**开源浏览器 AI 代理扩展：读页、对话、自动化多步任务**

以浏览器扩展形式运行的 AI 代理，侧边栏内与当前页面交互：可读取文本、表单、表格、PDF（经无障碍树），并可点击、输入、导航、上传下载完成多步任务（默认 130 步、可配置至 195 步）。提供 Ask/Act/Dev 三种权限模式与按站点的操作确认。模型由用户选择：托管默认端点、本地 llama.cpp/Ollama/vLLM 等 OpenAI 兼容服务器，或多家云 API（Chromium 内置 174 个 provider 卡片）。支持视觉模式、任务前计划生成、可复用工作流保存、定时任务与页面轮询监视。许可证 GPL-3.0-or-later。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Ask/Act/Dev 三模式控制代理权限，按站点弹窗确认关键操作
- 支持本地 OpenAI 兼容服务器（llama.cpp/Ollama/vLLM 等）与多家云 API
- Vision 模式以截图坐标执行点击/输入/滚动
- 已保存工作流可重运行、导出与分享；/schedule 与 /watch 定时与轮询

## 适用场景

- 让 AI 代理读页面、填表单并完成多步网页操作
- 本地模型驱动的浏览器自动化，无需 API key
- 论文页面摘要与引用核验（arXiv/PubMed）
- 把成功运行保存为可复用工作流重复执行

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Open-source AI browser agent for chatting with pages, automating tasks, and running multi-step workflows with your 
> L24: WebBrain is a web browser extension that puts an AI agent in a side panel next to
> L26: type, and navigate its way through. It runs on the model you choose — a local

## 星数曲线

```mermaid
xychart-beta
    title "webbrain-one/webbrain 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1819 --> 1993
    line [1833, 1847, 1853, 1857, 1858, 1869, 1876, 1880, 1885, 1886, 1889, 1893, 1898, 1903, 1906, 1907, 1911, 1922, 1929, 1936, 1948, 1949, 1950, 1956, 1976, 1979, 1979]
```

2026-12-03 1,833 → 2027-01-02 1,979（+146）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `ed353aee8de4` · [字段定义](../../DATASET.md)*
