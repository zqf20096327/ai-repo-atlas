# webbrain-one/webbrain

⭐ 1,979 · HTML · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/webbrain-one/webbrain) · [官网](https://webbrain.one) · 组织维护 · 中文 README

**浏览器侧栏 AI agent 扩展：与页面对话并自动执行任务**

面向 Chrome、Firefox、Edge 的浏览器扩展，在侧栏中提供 AI agent：读取当前页面、回答问题，或在 Act/Dev 模式下点击、输入、导航、填表、上传下载，执行多步工作流（可配置至多 195 步）。模型可自选：内置托管默认模型（无需 key）、本地 OpenAI 兼容服务器（llama.cpp/Ollama/vLLM 等）或云 API（171 张内置 provider 卡）。通过可访问性树读取页面，含截图视觉模式、计划审批、可复用工作流与定时/轮询任务。源码以 GPL-3.0-or-later 发布，可从商店安装或加载源码。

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

- Ask/Act/Dev 三模式控制 agent 权限，支持 /ask /act /dev 前缀指定
- 任选模型：托管默认、本地 llama.cpp/Ollama/vLLM/LM Studio 等 OpenAI 兼容服务器、171 张云 API provider 卡
- 经可访问性树读取页面文本、表单、PDF，另有截图坐标操控的视觉模式
- 可复用工作流、/schedule 定时任务、/watch 页面轮询、token 感知自动压缩上下文

## 适用场景

- 让 AI 总结当前页面并高亮原文出处
- 自动填写表单、抓取链接、跨站点导航执行任务
- 论文阅读：arXiv/PubMed 页面总结、引用核验与文献检索
- 本地模型离线驱动浏览器自动化，无需云 API

## 场景标签

`浏览器自动化` `聊天机器人` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Open-source AI browser agent for chatting with pages, automating tasks, and running multi-step workflows with your 
> L24: WebBrain is a web browser extension that puts an AI agent in a side panel next to
> L26: type, and navigate its way through. It runs on the model you choose — a local

## 星数曲线

```mermaid
xychart-beta
    title "webbrain-one/webbrain 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1799 --> 1995
    line [1815, 1833, 1847, 1853, 1857, 1858, 1869, 1876, 1880, 1885, 1886, 1889, 1893, 1898, 1903, 1906, 1907, 1911, 1922, 1929, 1936, 1948, 1949, 1950, 1956, 1976, 1979]
```

2026-12-02 1,815 → 2027-01-01 1,979（+164）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `dbf1f935d000` · [字段定义](../../DATASET.md)*
