# webbrain-one/webbrain

⭐ 1,885 · JavaScript · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/webbrain-one/webbrain) · [官网](https://webbrain.one) · 组织维护 · 中文 README

**面向浏览器用户的 AI 代理扩展：对话页面并自动执行多步任务**

WebBrain 是 Chrome/Firefox/Edge 浏览器扩展，在侧边栏提供 AI 代理：可读取页面内容、回答提问，或按任务执行点击、输入、导航、表单填写等操作。运行时支持三种 Ask/Act/Dev 模式与本地模型（llama.cpp、Ollama、vLLM 等 OpenAI 兼容服务器）、云端 API 或免配置的托管默认模型。多步代理循环可配置至 195 步，支持保存可复用工作流、定时任务、页面轮询监视与技能加载。安装走各浏览器应用商店，或从源码加载。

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

- Ask/Act/Dev 三种权限模式，逐步骤上限 195 步的多步代理循环
- 支持 157 个内置模型提供方卡片（Chromium）与本地 OpenAI 兼容服务器
- Vision 模式以截图坐标执行操作，仅发送屏幕变化区域
- 保存工作流、/schedule 定时任务、/watch 页面轮询监视

## 适用场景

- 让 AI 总结当前页面或提取页面中的特定链接
- 自动填写表单并在多个站点间导航完成任务
- 定时轮询页面，在满足条件时执行动作

## 场景标签

`浏览器自动化` `聊天机器人` · 领域:效率与自动化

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `9a236fb74f41` · [字段定义](../../DATASET.md)*
