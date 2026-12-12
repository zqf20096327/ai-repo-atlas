# webbrain-one/webbrain

⭐ 1,880 · JavaScript · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/webbrain-one/webbrain) · [官网](https://webbrain.one) · 组织维护 · 中文 README

**浏览器扩展 AI agent：在侧栏对话网页并自动化多步操作**

面向 Chrome、Firefox、Edge 的浏览器扩展，在侧栏提供 AI agent：可读取当前页面回答问题（Ask），或执行点击、输入、导航、填表等操作完成任务（Act），Dev 模式还支持读取源码、控制台与可逆页面编辑。支持多种模型来源：托管默认模型、OpenAI 兼容的本地服务器（llama.cpp/Ollama/vLLM 等）及多家云 API。提供多步工具循环、保存工作流、定时与页面监视任务、token 感知上下文压缩。永久安装 Firefox 版需通过 addons.mozilla.org 签名。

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

- Ask/Act/Dev 三种模式控制 agent 权限，支持 /ask /act /dev 前缀切换
- 本地模型支持：llama.cpp、Ollama、vLLM、LM Studio、Jan 等 OpenAI 兼容服务器
- 多步 agent 循环（可配置至 195 步）、可保存/导出/分享的工作流与演示录制（/teach）
- 经无障碍树读取页面，附 Vision 截图坐标模式与 Act 前计划审批

## 适用场景

- 让 AI 读取当前页面并总结、提取链接信息
- 把填表、搜索、导航等多步浏览器操作交给 agent 执行
- 定时监视页面变化并在条件满足时触发动作
- 接本地模型在无云 API 的情况下运行浏览器 agent

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Open-source AI browser agent for chatting with pages, automating tasks, and running multi-step workflows with your 
> L24: WebBrain is a web browser extension that puts an AI agent in a side panel next to
> L26: type, and navigate its way through. It runs on the model you choose — a local

## 星数曲线

```mermaid
xychart-beta
    title "webbrain-one/webbrain 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1686 --> 1897
    line [1703, 1706, 1714, 1718, 1719, 1726, 1729, 1731, 1741, 1750, 1753, 1757, 1758, 1764, 1765, 1781, 1815, 1833, 1847, 1853, 1857, 1858, 1869, 1876, 1880]
```

2026-11-13 1,703 → 2026-12-12 1,880（+177）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `3741be19404f` · [字段定义](../../DATASET.md)*
