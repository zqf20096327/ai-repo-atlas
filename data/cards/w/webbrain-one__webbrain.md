# webbrain-one/webbrain

⭐ 1,979 · HTML · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/webbrain-one/webbrain) · [官网](https://webbrain.one) · 组织维护

**面向浏览器用户的开源 AI agent 扩展，支持页面问答与多步自动化**

WebBrain 是 Chrome/Firefox/Edge 浏览器扩展，在侧边栏提供 AI agent：可读取当前页面并回答问题，也可代用户点击、输入、导航以执行多步任务。核心机制包括 Ask/Act/Dev 三种权限模式、基于无障碍树而非选择器的页面读取、结构化计划审批、可复用的工作流保存与定时/轮询任务。模型可自选：托管默认端点、OpenAI 兼容的本地服务器（llama.cpp/Ollama/vLLM 等）或云 API。以 GPL-3.0-or-later 许可发布，支持商店安装或从源码加载。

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

- Ask/Act/Dev 三模式控制 agent 权限，支持 /ask /act /dev 前缀切换
- 多步 agent 工具循环，最多可配置 195 步（默认 130）
- 兼容 OpenAI 协议的本地推理服务器与 172 张内置云 provider 卡片
- Vision 模式基于截图坐标操作，逐次仅发送屏幕变化部分

## 适用场景

- 总结当前页面并定位引用原文
- 让 agent 代为填写表单、搜索和导航
- 在 arXiv/PubMed 上总结论文并核验引用
- 将成功的自动化步骤保存为可复用工作流

## 场景标签

`浏览器自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Open-source AI browser agent for chatting with pages, automating tasks, and running multi-step workflows with your 
> L24: WebBrain is a web browser extension that puts an AI agent in a side panel next to
> L122: **WebBrain Compass 1.0** is the default and needs no API key or local setup.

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4947ee11ae77` · [字段定义](../../DATASET.md)*
