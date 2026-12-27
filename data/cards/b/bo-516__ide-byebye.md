# bo-516/ide-byebye

⭐ 31 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/bo-516/ide-byebye) · [官网](https://www.npmjs.com/package/ide-byebye) · 个人维护 · 中文 README

**前端开发者在运行中的应用里圈选元素并直接交给 AI 代理修改**

以构建工具插件（Vite/webpack/rspack/rsbuild/esbuild/Farm/Next.js/Angular CLI 等）形式运行于开发环境：⌘-点击页面元素后输入修改描述，生成含精确文件路径与行号的提示词，并自动打开或注入 Claude、Codex、Cursor 等 AI 代理。仅在 dev 环境运行、不附带模型或 AI SDK、不直接编辑文件，由代理完成实际修改。附实测对比数据（token、耗时、上下文占用）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ⌘-click 元素生成 @file #行号 格式提示词并自动交给已装代理
- 支持 9+ 种代理（Claude App/CLI、Codex、Cursor、Grok Build、Devin 等），含向已开启会话注入
- 附 27 次实测数据：相比文本描述中位数减少约 2/3 token、一半耗时
- 仅 dev 环境运行，本地 127.0.0.1 服务 + 进程令牌，不附带模型或 AI SDK

## 适用场景

- 开发 React/Vue/Angular 前端时让 AI 精确修改指定组件
- 减少 AI 修改 UI 时定位错文件的情况
- 把页面截图、计算样式或交互录制一并交给 AI 代理分析

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L64: |**Frameworks**|React, Vue, Svelte, Solid, Preact, Angular, plus Next.js, Nuxt and SvelteKit|
> L66: |**Agents**|Codex App, Claude App, Cursor, Grok Build, Claude Code CLI, OpenCode, Devin CLI, Antigravity IDE, Antig
> L68: It runs only in dev, ships no model or AI SDK, and never edits your files. It

## 星数曲线

```mermaid
xychart-beta
    title "bo-516/ide-byebye 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-28 31 → 2026-12-27 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `25cd1d41c352` · [字段定义](../../DATASET.md)*
