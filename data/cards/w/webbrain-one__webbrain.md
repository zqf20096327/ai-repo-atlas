# webbrain-one/webbrain

⭐ 1,765 · JavaScript · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/webbrain-one/webbrain) · [官网](https://webbrain.one) · 组织维护

**面向 Chrome/Firefox/Edge 用户的浏览器 AI agent 扩展**

WebBrain 是一个浏览器扩展，在侧边栏中提供 AI agent：可读取当前页面并回答问题（Ask）、执行点击/输入/导航/表单填写等操作（Act）、查看源码与网络并进行可逆页面编辑（Dev）。模型来源可选：托管默认模型（无需配置）、本地 OpenAI 兼容服务器（llama.cpp/Ollama/vLLM 等），或各类云 API，内置 129 张 provider 卡片。通过 accessibility tree 读取页面，Act 前可生成计划供批准，逐站权限提示，支持保存可复用 workflow、定时任务与页面轮询。以浏览器扩展商店安装或源码加载，GPL-3.0-or-later。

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

- Ask/Act/Dev 三种模式控制 agent 权限，/ask /act /dev 可手动切换
- 支持本地 OpenAI 兼容服务器与 129 个内置云 provider 卡片（Chromium）
- Vision 模式基于截图坐标操作，只发送变化区域
- 成功运行可保存为可复用 workflow，支持 /schedule 与 /watch 定时轮询

## 适用场景

- 让 AI 总结当前页面或找出页面中的特定链接
- 自动化填写表单、上传下载等多步浏览器操作
- 轮询页面并在条件满足时自动执行动作
- 用本地模型在浏览器内运行 agent 而不上传数据到云端

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Open-source AI browser agent for chatting with pages, automating tasks, and running multi-step workflows with your 
> L24: WebBrain is a web browser extension that puts an AI agent in a side panel next to
> L123: **Cloud APIs** — OpenAI, Anthropic Claude, Google Gemini, Azure OpenAI, AWS

## 星数曲线

```mermaid
xychart-beta
    title "webbrain-one/webbrain 星数(近 27 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 1508 --> 1788
    line [1559, 1568, 1574, 1578, 1581, 1582, 1594, 1531, 1679, 1687, 1690, 1697, 1703, 1706, 1714, 1718, 1719, 1726, 1729, 1731, 1741, 1750, 1753, 1757, 1758, 1764, 1765]
```

2026-10-27 1,559 → 2026-11-29 1,765（+206）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `7a522a3cf58c` · [字段定义](../../DATASET.md)*
