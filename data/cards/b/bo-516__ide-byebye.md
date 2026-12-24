# bo-516/ide-byebye

⭐ 31 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/bo-516/ide-byebye) · [官网](https://www.npmjs.com/package/ide-byebye) · 个人维护 · 中文 README

**前端开发者在运行中的应用里圈选元素，让 AI agent 精准定位文件与行号修改**

一个构建期插件（Vite/webpack/rspack/rsbuild/esbuild/Farm/Next.js/Angular CLI 等子路径接入），仅运行在 dev 模式。用户在运行中的应用里 ⌘/Ctrl 点击元素并输入修改要求，工具生成含 @file #lines 精确位置与上下文（截图、计算样式、组件实时状态、交互录制）的提示词，直接投递到已安装的 AI agent 客户端（Claude App、Codex、Cursor、Grok Build、Claude Code CLI、OpenCode、Devin 等，可投递到已开会话）。自身不携带模型或 AI SDK，不编辑文件；本地 127.0.0.1 服务器 + 进程令牌，路径限制在项目根内。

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

- ⌘-click 圈选元素生成含精确文件与行号的 agent 提示词
- 支持向已打开的 Codex/Grok/Devin 会话投递提示词
- 附 React 实测数据：相比文本描述中位数省约 2/3 tokens、时间约减半
- 仅 dev 运行、本地 127.0.0.1 + 进程令牌、路径限项目根

## 适用场景

- 让 AI 改前端 UI 时避免改错同名的相似组件
- 把设计修改直接指给正在使用的 agent 会话
- 减少 agent 在大仓库里 grep 找文件消耗的 tokens 与上下文

## 场景标签

 · 领域:开发者工具/AI 编码工作流

## 证据(README 行号)

> L68: It runs only in dev, ships no model or AI SDK, and never edits your files. It
> L69: builds the prompt and opens your agent, and the agent makes the change.
> L65: |**Build tools**|Vite, webpack, rspack, rsbuild, esbuild, Farm, Next.js (Turbopack and webpack), Angular CLI|

## 星数曲线

```mermaid
xychart-beta
    title "bo-516/ide-byebye 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-25 31 → 2026-12-24 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `123ff7e04c61` · [字段定义](../../DATASET.md)*
