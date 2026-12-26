# webbrain-one/webbrain

⭐ 1,949 · HTML · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/webbrain-one/webbrain) · [官网](https://webbrain.one) · 组织维护

**浏览器侧栏 AI 代理扩展：读页、对话、自动执行多步任务**

WebBrain 是 Chrome/Firefox/Edge 浏览器扩展，在侧栏中提供 AI 代理，可读取当前页面（文本、表单、PDF、表格，基于可访问性树）并执行点击、输入、导航、上传下载等操作，支持最长 195 步的多步工具循环与可复用的保存工作流。提供 Ask/Act/Dev 三种权限模式与计划审批机制，模型可自选：托管默认（无需配置）、本地 llama.cpp/Ollama 等 OpenAI 兼容服务器，或多家云 API。安装走各浏览器应用商店或源码加载。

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

- Ask/Act/Dev 三模式权限控制，操作前有逐站点权限提示
- 支持 llama.cpp、Ollama、vLLM 等本地 OpenAI 兼容服务器及 165 张内置云服务商卡片
- Vision 模式以截图坐标驱动操作，多步代理默认 130 步、可配置至 195 步
- 保存工作流、定时任务 /schedule 与页面轮询 /watch

## 适用场景

- 让 AI 总结当前页面或查找页面中的链接
- 自动填写表单、导航并完成多步网页操作
- 阅读论文时生成复现清单、构建多篇阅读路径
- 把成功的自动化操作保存为可重跑的工作流

## 场景标签

`浏览器自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Open-source AI browser agent for chatting with pages, automating tasks, and running multi-step workflows with your 
> L24: WebBrain is a web browser extension that puts an AI agent in a side panel next to
> L26: type, and navigate its way through. It runs on the model you choose — a local

## 星数曲线

```mermaid
xychart-beta
    title "webbrain-one/webbrain 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1739 --> 1968
    line [1758, 1764, 1765, 1781, 1815, 1833, 1847, 1853, 1857, 1858, 1869, 1876, 1880, 1885, 1886, 1889, 1893, 1898, 1903, 1906, 1907, 1911, 1922, 1929, 1936, 1948, 1949]
```

2026-11-27 1,758 → 2026-12-26 1,949（+191）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `a829ea356cc6` · [字段定义](../../DATASET.md)*
