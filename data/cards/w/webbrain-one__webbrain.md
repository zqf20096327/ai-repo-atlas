# webbrain-one/webbrain

⭐ 1,950 · HTML · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/webbrain-one/webbrain) · [官网](https://webbrain.one) · 组织维护 · 中文 README

**浏览器侧栏 AI agent 扩展：读页、自动化操作与多步任务**

WebBrain 是 Chrome/Firefox/Edge 浏览器扩展，在侧栏中提供 AI agent：读取当前页面的文本、表单、表格与 PDF，并可在 Ask/Act/Dev 三种权限模式下点击、输入、导航、上传下载、填写表单，最多可配置 195 步的多步工具循环。模型由用户自选：默认托管端点 WebBrain Compass 1.0 无需配置，也可指向本地 llama.cpp/Ollama/vLLM 等 OpenAI 兼容服务器，或 166 张内置云服务商卡片。通过访问性树而非选择器读取页面，关键操作前有逐站点权限提示；支持截图视觉模式、计划审批、可复用工作流与定时任务。源码以 git clone 加载 unpacked 方式安装，GPL-3.0-or-later 许可。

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

- Ask/Act/Dev 三模式权限控制与逐站点操作确认
- 支持本地 OpenAI 兼容服务器与 166 张内置云服务商卡片（Chromium 版）
- 基于访问性树读取页面，提供截图驱动的 Vision 模式
- 可保存工作流、定时任务与页面轮询（/schedule、/watch）

## 适用场景

- 让 agent 总结当前页面并定位引用出处
- 自动填写表单、导航并完成多步浏览器任务
- 本地模型环境下在浏览器内使用 AI 助手
- 在 arXiv/PubMed 论文页生成复现清单与阅读路径

## 场景标签

`浏览器自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L24: WebBrain is a web browser extension that puts an AI agent in a side panel next to
> L26: type, and navigate its way through. It runs on the model you choose — a local
> L172: **Cloud APIs** — OpenAI, Anthropic Claude, Google Gemini, Azure OpenAI, AWS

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `90793b213907` · [字段定义](../../DATASET.md)*
