# webbrain-one/webbrain

⭐ 1,898 · JavaScript · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/webbrain-one/webbrain) · [官网](https://webbrain.one) · 组织维护

**浏览器扩展 AI agent：对话页面、代操作浏览器、多步任务**

WebBrain 是 Chrome/Firefox/Edge 浏览器扩展，在侧边栏放置一个 AI agent：可读取当前页面（经无障碍树解析文本、表单、PDF）、代用户点击/输入/导航/填表，并按 Ask/Act/Dev 三种模式控制权限。模型可自选：本地 OpenAI 兼容服务器（llama.cpp、Ollama、vLLM 等）、云 API，或无需配置的托管默认模型。提供多步工具循环（可配至 195 步）、保存工作流、定时与轮询任务、技能加载、上下文自动压缩与逐站点权限确认。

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

- Ask/Act/Dev 三模式控制 agent 权限边界
- 支持本地 OpenAI 兼容服务器与内置 159 张云服务商卡片
- 多步 agent 循环（默认 130 步）与 Act 前计划审批
- 保存工作流、/schedule、/watch 定时轮询与 /teach 演示学习

## 适用场景

- 让 AI 总结当前页面或抽取页面中的链接
- 用自然语言让 agent 填表、搜索、跨站点导航
- 设置 /watch 轮询页面并在条件满足时执行动作

## 场景标签

`浏览器自动化` `聊天机器人` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Open-source AI browser agent for chatting with pages, automating tasks, and running multi-step workflows with your 
> L24: WebBrain is a web browser extension that puts an AI agent in a side panel next to
> L26: type, and navigate its way through. It runs on the model you choose — a local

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `19eea7ad0111` · [字段定义](../../DATASET.md)*
