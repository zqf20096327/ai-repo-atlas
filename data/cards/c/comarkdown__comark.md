# comarkdown/comark

⭐ 1,119 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/comarkdown/comark) · [官网](https://comark.dev) · 组织维护

**流式渲染 AI 输出的 Markdown 解析渲染库，支持多框架**

开源 Markdown 解析与渲染库：将 CommonMark/GFM 解析为紧凑可序列化文档，可在构建期、运行时或流式过程中解析，同一文档渲染到 HTML、ANSI 终端、Vue、React、Svelte、Angular。内置流式自动补全未闭合语法（未终止的加粗、代码块、半开组件），使 AI 输出逐帧正确渲染。组件与属性语法为可选扩展，兼容 markdown-it 插件，提供 Shiki、KaTeX、Mermaid 等插件，核心基于 markdown-exit。面向需要在应用中渲染 LLM 流式输出的前端开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式渲染时自动补全未闭合语法，AI 输出逐帧正确显示
- 一次解析，渲染到 HTML/ANSI/Vue/React/Svelte/Angular
- 解析与渲染解耦：服务端解析后传输可序列化文档，客户端免再解析
- 组件与属性语法基于 MDC 五年生产使用经验，兼容 markdown-it 插件

## 适用场景

- 在聊天界面中流式渲染 LLM 返回的 Markdown 回复
- 用自定义组件扩展 Markdown 生成生成式 UI
- 同一内容源在多前端框架与终端间复用渲染

## 场景标签

 · 领域:前端工具/内容渲染

## 证据(README 行号)

> L12: Comark is an open-source Markdown parser and renderer with components, attributes, and plugins. It streams AI outpu
> L26: - **Streaming built in**: auto-close completes unterminated syntax (`**bold`, open code fences, half-open component

## 星数曲线

```mermaid
xychart-beta
    title "comarkdown/comark 星数(近 21 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1069 --> 1123
    line [1073, 1094, 1097, 1098, 1101, 1102, 1104, 1105, 1107, 1108, 1109, 1108, 1111, 1112, 1114, 1115, 1116, 1114, 1117, 1119, 1119]
```

2026-11-07 1,073 → 2026-12-07 1,119（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `a5cc4949334b` · [字段定义](../../DATASET.md)*
