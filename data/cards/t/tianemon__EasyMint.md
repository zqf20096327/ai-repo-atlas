# tianemon/EasyMint

⭐ 106 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/tianemon/EasyMint) · [官网](https://tianemon.github.io/EasyMint/) · 个人维护 · 中文 README

**面向非技术用户的桌面 AI 编程工作台**

基于 Electron 的桌面 AI 编程平台，内置 Pi Coding Agent 引擎，覆盖 macOS/Windows/Linux。用户通过四步表单（基本信息、功能清单、视觉方向、交付偏好）把模糊想法转成项目约束，再由 Mint 多 Agent 分工（项目经理/编码/验收）推进原型与实现。提供三档权限（只读/标准/完全访问）、沙盒执行、本地数据存储、手机端局域网配对、记忆与定时任务。支持多供应商模型预设与自定义兼容接口，模型调用按供应商计费。安装包未经 Apple 签名公证，macOS 需手动放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四步项目定义表单把模糊想法转成可讨论的项目约束
- Mint/Builder/Evaluator 多 Agent 分工与类型化子 Agent 委派
- 三档权限与系统沙盒（Seatbelt/bubblewrap/MXC）执行前判定
- 自动发现并复用 Claude Code、Codex、GitHub Agent Skills 生态

## 适用场景

- 不会写代码的人通过对话和表单做出自己的小产品
- 开发者把它作为日常多 Agent 编程工作台
- 界面项目先试用 HTML 原型再确认正式实现
- 手机扫码在局域网内查看和推进电脑上的开发会话

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L18: 说出你想做什么，与 Mint 一起明确功能，在同一个桌面工作台里推进设计、开发与验收。需要原型的界面项目，可以先选择视觉方向、试用可交互页面，再确认正式实现。
> L20: EasyMint 内置 Pi Coding Agent 编程引擎，支持 macOS、Windows 和 Linux：新手可以通过项目引导逐步推进，开发者可以把它作为日常的多 Agent 编程工作台。
> L218: 内置 **Anthropic、OpenAI、OpenAI Codex、GitHub Copilot、OpenRouter、DeepSeek、智谱 GLM（Z.AI）、Kimi、MiniMax、Qwen、小米 MiMo、xAI、G

## 星数曲线

```mermaid
xychart-beta
    title "tianemon/EasyMint 星数(近 15 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 85 --> 109
    line [88, 87, 89, 92, 94, 97, 98, 100, 101, 102, 103, 104, 107, 106, 106]
```

2026-11-14 88 → 2026-12-13 106（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `2355be2d0dfb` · [字段定义](../../DATASET.md)*
