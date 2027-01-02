# mdocui/mdocui

⭐ 46 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mdocui/mdocui) · [官网](https://mdocui.dev) · 个人维护

**给 AI 聊天应用渲染流式生成式 UI 的开源库**

mdocUI 是面向 AI 聊天与应用的开源生成式 UI 库：模型输出普通 markdown 并以 Markdoc 标签插入图表、表单、表格、卡片和按钮，库在回复流式传输时同步渲染。支持 React 渲染器（24 个默认组件）与 Web Components（适配任意框架），提供流式解析器、组件注册表、系统提示词生成器、CLI 脚手架和 devtools 调试面板，并提供对接 Vercel AI SDK、AG-UI、LangChain/LangGraph 的适配包。当前为 Beta 状态，API 可能随小版本变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 流式渲染：回复传输过程中同步解析并渲染 markdown 与 Markdoc 标签组件
- React 渲染器与 Web Components 自定义元素两种接入方式
- 提供 Vercel AI SDK、AG-UI、LangChain/LangGraph 适配包
- CLI 脚手架、系统提示词生成器与 devtools 调试面板

## 适用场景

- 为 LLM 聊天应用渲染带图表、表单、卡片的流式回复
- 用 Web Components 在非 React 框架中接入生成式 UI
- 搭建产品分析、预订助手、行程规划类 AI 界面

## 场景标签

 · 领域:AI 应用开发/UI 库

## 证据(README 行号)

> L18: Open-source generative UI library for AI chat and apps. Works with React, or with any framework through web compone
> L42: |`@mdocui/ai-sdk`|`<MdocMessage>` for Vercel AI SDK `useChat` messages|Beta|
> L44: |`@mdocui/langchain`|Stream LangChain and LangGraph output into any mdocUI renderer|Beta|

## 星数曲线

```mermaid
xychart-beta
    title "mdocui/mdocui 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-12-04 46 → 2027-01-02 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b267780b732a` · [字段定义](../../DATASET.md)*
