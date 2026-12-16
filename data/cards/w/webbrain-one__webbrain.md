# webbrain-one/webbrain

⭐ 1,893 · JavaScript · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/webbrain-one/webbrain) · [官网](https://webbrain.one) · 组织维护 · 中文 README

**浏览器侧栏 AI 代理扩展：对话页面并自动执行网页任务**

面向 Chrome/Firefox/Edge 的浏览器扩展，在侧栏提供 AI 代理：读取页面（经无障碍树）、点击/输入/导航、填写表单、下载文件，支持多步自主工具循环（默认 130 步）。模型由用户选择：本地 llama.cpp/Ollama 等 OpenAI 兼容服务器、托管默认模型或云 API，内置 157 个提供商卡片。三种模式（Ask/Act/Dev）控制权限，含计划审批、保存工作流、定时任务与提示注入防御文档。从商店安装或从源码加载。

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

- Ask/Act/Dev 三模式权限控制，敏感操作前有站点级权限提示
- 支持本地 OpenAI 兼容服务器（llama.cpp/Ollama/vLLM 等）与 157 个内置提供商卡片
- Vision 模式以截图坐标执行点击，Plan-before-Act 结构化计划审批
- 保存工作流、/watch 页面轮询、/teach 演示学习

## 适用场景

- 让 AI 总结当前页面或提取页面中的链接
- 自动化多步网页操作，如填表、搜索、导航
- 轮询页面并在满足条件时自动执行动作

## 场景标签

`浏览器自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Open-source AI browser agent for chatting with pages, automating tasks, and running multi-step workflows with your 
> L24: WebBrain is a web browser extension that puts an AI agent in a side panel next to
> L123: **Cloud APIs** — OpenAI, Anthropic Claude, Google Gemini, Azure OpenAI, AWS

## 星数曲线

```mermaid
xychart-beta
    title "webbrain-one/webbrain 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1701 --> 1910
    line [1718, 1719, 1726, 1729, 1731, 1741, 1750, 1753, 1757, 1758, 1764, 1765, 1781, 1815, 1833, 1847, 1853, 1857, 1858, 1869, 1876, 1880, 1885, 1886, 1889, 1893]
```

2026-11-17 1,718 → 2026-12-16 1,893（+175）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `d6e9dd710837` · [字段定义](../../DATASET.md)*
