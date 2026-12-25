# PhytechGit/react-native-markdown

⭐ 3 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/PhytechGit/react-native-markdown) · 组织维护

**为 React Native 与 Web 开发者提供支持 AI 流式输出的纯 JS Markdown 渲染库**

面向 React Native 与 Web 的纯 JS Markdown 渲染器，无原生代码，可在 Expo Go、新旧架构与 Web 上运行。核心机制包括：针对 AI 聊天输出的流式增量解析与不完整 Markdown 修复，已完成块记忆化不再重渲染；逐块 RTL 方向检测；CommonMark/GFM 支持（表格、任务列表、脚注、告警）；内置 18 类语言家族的无依赖语法高亮；LaTeX 数学转 Unicode；以及通过 defineComponent 在 Markdown 内嵌入自定义 React 组件。唯一运行时依赖是 marked。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式增量解析：仅重解析最后未完成块，已完成块记忆化
- 逐块 RTL 方向检测，支持希伯来语/阿拉伯语等混排
- 内置无依赖分词器，覆盖 18 类语言家族语法高亮与 5 种代码主题
- defineComponent 可在 Markdown 内渲染自定义 React 组件

## 适用场景

- 在 AI 聊天应用中渲染流式返回的 Markdown 回答
- 在 React Native 与 Web 上统一渲染含表格、代码高亮的 Markdown
- 渲染包含 RTL 语言的 AI 多语言回答
- 在 Markdown 内容中嵌入图表等自定义组件

## 场景标签

 · 领域:移动/Web 开发 UI 组件库

## 证据(README 行号)

> L5: **Markdown for React Native that keeps up with AI chat, in pure JS with zero native code.** Streaming with repair of
> L25: - **Built for AI chat**: incremental parsing and repair of partial Markdown, finished blocks are memoized, and comp
> L117: ## Streaming (AI chat)

## 星数曲线

```mermaid
xychart-beta
    title "PhytechGit/react-native-markdown 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e18324ee34fa` · [字段定义](../../DATASET.md)*
