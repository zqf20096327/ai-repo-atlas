# webbrain-one/webbrain

⭐ 1,781 · JavaScript · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/webbrain-one/webbrain) · [官网](https://webbrain.one) · 组织维护

**浏览器侧栏 AI agent：页面问答、任务自动化与多步工作流**

WebBrain 是 Chrome/Firefox/Edge 浏览器扩展，在侧栏提供 AI agent：读取当前页面、回答问题，或代理用户执行点击、输入、导航、表单填写等操作，并支持多步自主工具循环、可保存/分享的工作流与定时/轮询任务。模型由用户自选：默认托管模型免配置，也可接入本地 llama.cpp/Ollama/vLLM 等 OpenAI 兼容服务器或多家云 API。通过 Ask/Act/Dev 三种模式与逐站权限提示控制 agent 可执行的操作范围。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Ask/Act/Dev 三模式控制 agent 权限，敏感操作前有逐站权限提示
- 支持本地 OpenAI 兼容服务器（llama.cpp/Ollama/vLLM/LM Studio 等）与 151 张内置云 provider 卡片
- Vision 模式以截图坐标操作页面，Act 前可生成结构化计划供审批
- 成功运行可编译为可复用、可导出分享的工作流，支持 /schedule 与 /watch 定时轮询

## 适用场景

- 让 AI 总结当前页面或提取页面中的链接
- 让 agent 自动完成表单填写、多步导航等浏览器任务
- 用本地模型在浏览器内运行 agent，不依赖云 API
- 定时轮询页面变化并在满足条件时执行动作

## 场景标签

`浏览器自动化` `文档问答` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Open-source AI browser agent for chatting with pages, automating tasks, and running multi-step workflows with your 
> L26: type, and navigate its way through. It runs on the model you choose — a local
> L123: **Cloud APIs** — OpenAI, Anthropic Claude, Google Gemini, Azure OpenAI, AWS
> L126: Settings → Models → LLM ships **151 built-in provider cards on Chromium** (150 on Firefox),

## 星数曲线

```mermaid
xychart-beta
    title "webbrain-one/webbrain 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 1506 --> 1806
    line [1568, 1574, 1578, 1581, 1582, 1594, 1531, 1679, 1687, 1690, 1697, 1703, 1706, 1714, 1718, 1719, 1726, 1729, 1731, 1741, 1750, 1753, 1757, 1758, 1764, 1765, 1781]
```

2026-10-28 1,568 → 2026-11-30 1,781（+213）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `e7db7ede2299` · [字段定义](../../DATASET.md)*
