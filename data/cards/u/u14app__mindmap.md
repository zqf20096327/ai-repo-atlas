# u14app/mindmap

⭐ 22 · TypeScript · NOASSERTION · 推送 2026-11-06 · [GitHub](https://github.com/u14app/mindmap) · [官网](https://mindmap.u14.app) · 个人维护 · 中文 README

**React 思维导图运行时库，AI 流式输出可选功能**

基于 React 与 TypeScript 的交互式 SVG 思维导图运行时，v0.9 拆分为 headless Document Runtime、静态渲染、只读查看、编辑器、可选 Features 与语法扩展等多个包入口。解析器接受 Markdown 式树形语法，支持任务状态、备注、折叠、标签、LaTeX 等扩展。AI Feature 为可选模块：接受宿主生成器或内置 OpenAI 兼容适配器，支持流式 Markdown 与完成校验策略（strict/legacy），生成结果作为一次历史提交，取消/失败回滚文档。pnpm 安装，React/ReactDOM 为 peer 依赖。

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

- 模块化包入口：core（无 React 依赖）、static、viewer、editor 分离
- AI Feature 支持流式 Markdown 生成，内置 OpenAI 兼容适配器与完成校验策略
- Markdown 式语法扩展：任务状态、备注、折叠、标签、LaTeX、跨链接
- 输入边界校验：100 万 UTF-16 字符、20,000 节点、256 层嵌套硬限制

## 适用场景

- 在 React 应用中嵌入可编辑或只读思维导图
- 将 LLM 流式输出渲染为实时更新的思维导图
- headless 解析、布局与 patch 处理 Markdown 式导图数据

## 场景标签

 · 领域:前端组件库/知识可视化

## 证据(README 行号)

> L6: Open MindMap is a modular React and TypeScript runtime for interactive SVG mind maps. Version 0.9.0 separates the he
> L86: - `features/ai`
> L97: The AI Feature accepts a host generator that returns complete Markdown or an async iterable of Markdown chunks. The

## 星数曲线

```mermaid
xychart-beta
    title "u14app/mindmap 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-25 22 → 2026-12-24 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `40c8e8268e01` · [字段定义](../../DATASET.md)*
