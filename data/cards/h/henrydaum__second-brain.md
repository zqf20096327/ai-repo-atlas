# henrydaum/second-brain

⭐ 698 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/henrydaum/second-brain) · 个人维护

**自托管的插件式 AI 代理系统，像操作系统一样组织代理能力**

自托管的 AI 代理，采用微内核+插件架构：内核（约1万行标准库 Python）负责安全策略与调用链审计，浏览器、文件管理、聊天、代理循环、模型后端全部是可读可替换的插件。代理可在真实 Chrome 中浏览、后台执行定时任务、按需编写并热加载新插件。零第三方依赖、无 pip/npm 安装，需 Python 3.12+ 与 git，源码克隆后直接运行。支持 ChatGPT 计划登录或多家模型后端，含手机通知与 Web 界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 微内核架构：内核+插件，保存即热加载、删除即卸载
- 代理与用户共享真实浏览器，可随时接管继续执行
- 基于调用链的模块化安全策略（free/ask/never 三级裁决）
- 零第三方依赖：仅标准库，直接对接各模型供应商 API

## 适用场景

- 在自己电脑上运行可观测、可接管网页操作的 AI 助手
- 通过对话让代理编写新插件扩展自身能力
- 需要可控权限与审计的本地代理部署场景

## 场景标签

`Agent 框架` `浏览器自动化` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: Second Brain is a self-hosted AI agent built like an operating system. This GitHub repository comes with two parts: 
> L5: Second Brain comes with a set of bundled plugins that are an example of what can be built. The AI agent is a set of 
> L13: **A browser you share with your agent.** The agent browses in a real Chrome on your computer, and you can watch the

## 星数曲线

```mermaid
xychart-beta
    title "henrydaum/second-brain 星数(近 15 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 685 --> 697
    line [686, 687, 688, 689, 690, 691, 692, 693, 692, 691, 693, 694, 695, 696, 696]
```

2026-11-20 686 → 2026-12-19 696（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `24f19684e4d6` · [字段定义](../../DATASET.md)*
