# webbrain-one/webbrain

⭐ 1,869 · JavaScript · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/webbrain-one/webbrain) · [官网](https://webbrain.one) · 组织维护 · 中文 README

**面向浏览器用户的 AI 代理扩展：读页问答并自动执行网页任务**

WebBrain 是 Chrome/Firefox/Edge 浏览器扩展（monorepo），在侧边栏内置 AI 代理：可读取当前页面回答问题（Ask），或代用户点击、输入、导航、填表完成多步任务（Act/Dev）。模型由用户选择：托管默认、本地 OpenAI 兼容服务器（llama.cpp/Ollama 等）或云 API，内置 155 个供应商卡片。支持计划审批、可保存工作流、定时与轮询任务、按标签页会话。安装来自各浏览器商店或源码加载；Firefox 永久安装需签名。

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
- 自选模型：本地 llama.cpp/Ollama/vLLM 服务器、云 API 或托管默认
- 成功运行可编译为可复用、可导出的工作流；支持 /schedule 定时与 /watch 轮询
- 基于可访问性树读取页面，含 Vision 截图坐标操作模式

## 适用场景

- 让 AI 总结当前页面或提取页面中的链接
- 自动填写表单、导航并完成多步网页操作
- 将一次成功的操作保存为可重跑的工作流
- 定时或轮询监控页面变化并触发动作

## 场景标签

`浏览器自动化` `工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Open-source AI browser agent for chatting with pages, automating tasks, and running multi-step workflows with your 
> L24: WebBrain is a web browser extension that puts an AI agent in a side panel next to
> L126: Settings → Models → LLM ships **155 built-in provider cards on Chromium** (154 on Firefox),

## 星数曲线

```mermaid
xychart-beta
    title "webbrain-one/webbrain 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1662 --> 1875
    line [1679, 1687, 1690, 1697, 1703, 1706, 1714, 1718, 1719, 1726, 1729, 1731, 1741, 1750, 1753, 1757, 1758, 1764, 1765, 1781, 1815, 1833, 1847, 1853, 1857, 1858, 1858]
```

2026-11-08 1,679 → 2026-12-08 1,858（+179）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `eb0735bd9112` · [字段定义](../../DATASET.md)*
