# OthmanAdi/openui-forge

⭐ 30 · PowerShell · MIT · 推送 2026-12-10 · [GitHub](https://github.com/OthmanAdi/openui-forge) · [官网](https://spruce-prism-8yya.here.now/) · 个人维护 · 中文 README

**为编码 agent 提供 OpenUI 生成式 UI 集成技能**

OpenUI Forge 是面向 Codex、Claude Code、Cursor 等编码 agent 的生成式 UI 技能：指向已有 React 项目后，agent 可检测 OpenUI 依赖、组件库、流式路由等要素，执行 scaffold/component/integrate/prompt/validate 六个工作流，将模型流式输出接入带类型的 UI 组件并验证渲染。支持 12 条后端集成路径、14 个可安装技能（含中文版）与 11 个 agent 平台，提供 Bash/PowerShell 校验脚本与十步集成检查。前端脚手架针对 React；Vue/Svelte 需用上游渲染器。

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

- 12 条后端集成路径（Node/Python/Go/Rust/C#/Java/Ruby/PHP/Elixir 等）
- 14 个可安装技能，含按栈拆分变体与中文版
- 六个工作流：检查、脚手架、组件定义、集成、提示词生成、验证
- 十步验证检查依赖、路由、传输与跨域等环节

## 适用场景

- 在已有 React 项目中接入 OpenUI 生成式 UI
- 为不同后端技术栈选择对应的流式适配模板
- 在多个 agent 平台上安装针对特定栈的技能

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: OpenUI Forge is a **generative UI skill for Codex, Claude Code, Cursor, and other coding agents**. Point it at an ex
> L50: Forge includes **12 backend integration paths**, **14 installable skills** (the full skill, 12 stack variants, and 

## 星数曲线

```mermaid
xychart-beta
    title "OthmanAdi/openui-forge 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-18", "2026-12-19"]
    y-axis "stars" 23 --> 31
    line [24, 25, 26, 27, 28, 29, 30, 30]
```

2026-11-20 24 → 2026-12-19 30（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `986ca0465254` · [字段定义](../../DATASET.md)*
