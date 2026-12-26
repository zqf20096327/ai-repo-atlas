# rjcuff/easeui

⭐ 23 · TypeScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/rjcuff/easeui) · [官网](https://easeui.dev) · 个人维护

**带缓动与弹簧动画的 React 组件库，经 shadcn CLI 安装为源码**

面向 React 项目的动画组件库，组件安装为 TypeScript 源文件，可读取和修改每一行。覆盖六大类：基础组件（按钮、输入、toast、命令面板等）、AI 界面组件（消息气泡、流式文本、模型选择器、工具调用与审批、diff 审查、语音输入、用量表）、图表数据、视觉效果、卡片与整页块。动效以 transform 和 opacity 实现，100-300ms，支持键盘与屏幕阅读器，响应系统减少动效设置。要求 Tailwind CSS 4 与 shadcn CLI，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 组件以 TypeScript 源文件形式经 shadcn registry 安装，可自由修改
- 含 AI 界面组件：流式消息、模型选择器、工具调用与审批、diff 审查、语音输入
- 动效 100-300ms、仅用 transform/opacity，内置无障碍与 reduced motion 支持
- 提供 MCP server 与 skill，供编码 agent 搜索目录并安装组件

## 适用场景

- 为 React 项目添加统一动效的按钮、表单与覆盖层组件
- 搭建 AI 聊天/agent 界面的消息流、工具调用与 diff 审查 UI
- 用整页块快速拼装落地页、定价页与仪表盘

## 场景标签

 · 领域:前端开发/UI 组件库

## 证据(README 行号)

> L9:  React components that move naturally.
> L44: |**Agents**|Pieces for AI interfaces. A message bubble, streaming text and messages, a reasoning disclosure, loadin
> L56: easeUI works in any React project that uses Tailwind CSS 4 and the shadcn CLI.

## 星数曲线

```mermaid
xychart-beta
    title "rjcuff/easeui 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-27 23 → 2026-12-26 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4dc55e6d467e` · [字段定义](../../DATASET.md)*
