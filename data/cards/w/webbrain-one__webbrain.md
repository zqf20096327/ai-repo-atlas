# webbrain-one/webbrain

⭐ 1,906 · HTML · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/webbrain-one/webbrain) · [官网](https://webbrain.one) · 组织维护

**浏览器扩展形式的 AI 网页代理：读页、操作与多步工作流**

WebBrain 是 Chrome/Firefox/Edge 浏览器扩展，在侧边栏提供 AI 代理：可读取当前页面内容并回答问题，也可执行点击、输入、导航、上传下载、填表等操作，并支持多步自主工具循环（可配置至多 195 步）。模型可自选：默认托管模型 WebBrain Compass 1.0 免配置，也可指向本地 llama.cpp/Ollama/vLLM 等 OpenAI 兼容服务器或多家云端 API。提供 Ask/Act/Dev 三种权限模式、斜杠命令、保存工作流、定时任务与页面监视。默认许可为 GPL-3.0-or-later。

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

- Ask/Act/Dev 三种模式控制代理可执行的操作范围
- 支持本地 OpenAI 兼容服务器（llama.cpp/Ollama/vLLM/sglang 等）与 159 张内置云端 provider 卡片
- Vision 模式以截图坐标驱动点击、输入与滚动
- 保存工作流、/schedule 定时任务与 /watch 页面轮询

## 适用场景

- 让 AI 总结当前打开的网页并提取相关链接
- 自动填写表单、点击导航完成多步网页操作
- 定时监视某个页面，满足条件时自动执行动作
- 接本地模型在浏览器内使用 AI 代理而不上传数据

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L24: WebBrain is a web browser extension that puts an AI agent in a side panel next to
> L66: |**Ask**|Read-only. Reads the page, answers questions, fetches URLs.|
> L67: |**Act**|Clicks, types, navigates, uploads, downloads, fills forms.|

## 星数曲线

```mermaid
xychart-beta
    title "webbrain-one/webbrain 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1712 --> 1923
    line [1729, 1731, 1741, 1750, 1753, 1757, 1758, 1764, 1765, 1781, 1815, 1833, 1847, 1853, 1857, 1858, 1869, 1876, 1880, 1885, 1886, 1889, 1893, 1898, 1903, 1906]
```

2026-11-20 1,729 → 2026-12-19 1,906（+177）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `d59ad1004546` · [字段定义](../../DATASET.md)*
