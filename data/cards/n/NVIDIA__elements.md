# NVIDIA/elements

⭐ 125 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/NVIDIA/elements) · [官网](https://nvidia.github.io/elements/) · 组织维护

**面向 AI 工厂/机器人/自动驾驶的 UI SDK 与 agent 工具包**

NVIDIA Elements 是一套 UI SDK 与面向 agent 的开发者工具集：以 Web Components 形式提供设计系统组件，可在 React、Angular、Vue、Svelte、Lit 及纯 HTML 等多种框架与混合技术栈中运行。仓库含 starters、core 组件库、themes、styles 等多个子项目，并配有 CLI 与 MCP server，向终端和 AI 助手暴露组件 API、tokens、示例、导入校验与安装流程；通过 mise + pnpm 统一管理工具链，使用 Semantic Release 自动化发布。README 主要面向贡献者描述开发与 PR 流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 与 MCP 将组件 API、tokens、示例、校验与设置暴露给终端和 AI 助手
- 框架无关：Web Components 支持 React/Angular/Vue/Svelte/Lit/纯 HTML/服务端模板
- 包含 starters、core、themes、styles 等子项目的 monorepo 结构
- 提供 skills 安装命令与 lint 静态分析指导

## 适用场景

- 为 AI/ML 工作负载构建运维操作界面
- 搭建自动驾驶工具与机器人控制台 UI
- 让 AI 助手读取组件 API 与用法定义

## 场景标签

 · 领域:开发者工具/UI 设计系统

## 证据(README 行号)

> L5: - **Agent-ready tooling:** CLI and MCP expose component APIs, tokens, examples, imports, validation, and setup to te
> L7: - **Built for AI infrastructure:** Operational UI for AI/ML workloads, autonomous vehicle tools, and robotics consol

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/elements 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-26", "2026-11-29", "2026-12-05", "2026-12-10", "2026-12-17"]
    y-axis "stars" 118 --> 126
    line [119, 120, 121, 122, 124, 125, 125]
```

2026-11-18 119 → 2026-12-17 125（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `158966c79c9a` · [字段定义](../../DATASET.md)*
