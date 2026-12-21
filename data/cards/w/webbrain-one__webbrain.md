# webbrain-one/webbrain

⭐ 1,911 · HTML · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/webbrain-one/webbrain) · [官网](https://webbrain.one) · 组织维护 · 中文 README

**面向浏览器用户的开源 AI agent 扩展，支持页面对话与任务自动化**

WebBrain 是 Chrome/Firefox/Edge 浏览器扩展，在侧边栏提供 AI agent：可阅读当前页面（经无障碍树读取文本、表单、表格、PDF）、代用户点击/输入/导航，并支持 Ask/Act/Dev 三种权限模式与多步工具循环（默认 130 步）。模型可自选：内置默认模型无需配置，或接入 llama.cpp/Ollama/vLLM 等 OpenAI 兼容本地服务器，或 163 张云 API provider 卡。另含视觉模式、计划审批、保存的工作流与定时任务。需通过浏览器扩展商店安装或源码加载。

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

- Ask/Act/Dev 三模式权限控制，按消息自动选择或以 /ask /act /dev 指定
- 多步自主工具循环（可配置至 195 步）与 Act 前的结构化计划审批
- 163 张内置 provider 卡，含 OpenAI 兼容本地服务器与 WebGPU 本地选项
- 保存工作流、/schedule 定时任务与 /watch 页面轮询

## 适用场景

- 让 agent 代我在网页上填表、搜索、导航执行任务
- 对当前页面提问、总结并核对支持性引文
- 用本地 Ollama/llama.cpp 模型在浏览器内运行 agent
- 把成功运行保存为可复用工作流并定期轮询页面

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Open-source AI browser agent for chatting with pages, automating tasks, and running multi-step workflows with your 
> L24: WebBrain is a web browser extension that puts an AI agent in a side panel next to
> L26: type, and navigate its way through. It runs on the model you choose — a local

## 星数曲线

```mermaid
xychart-beta
    title "webbrain-one/webbrain 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 1724 --> 1928
    line [1741, 1750, 1753, 1757, 1758, 1764, 1765, 1781, 1815, 1833, 1847, 1853, 1857, 1858, 1869, 1876, 1880, 1885, 1886, 1889, 1893, 1898, 1903, 1906, 1907, 1911]
```

2026-11-22 1,741 → 2026-12-21 1,911（+170）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3ff8646cf02a` · [字段定义](../../DATASET.md)*
