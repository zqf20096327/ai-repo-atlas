# minorcell/mini-claude-code

⭐ 72 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/minorcell/mini-claude-code) · [官网](https://minorcell.dev/projects/mini-claude-code) · 个人维护 · 中文 README

**零依赖 TypeScript 教学版 Code Agent：从零演示 Agent 构建原理**

面向 Agent 开发初学者的教学项目，提供极简 Code Agent 的完整可运行实现：仅用原生 fetch 与 Node.js 内置模块实现代码读取、局部编辑、文本搜索、Shell 执行与长对话摘要压缩。配套 Bilibili 视频、Issue 教案与交互式教学站点；仓库含约 100 行的极简入门示例与约 800 行的核心代码（Agent Loop、上下文压缩、安全分级、终端 REPL）。需 Node.js ≥ 22.6 或 Bun，通过环境变量配置 OpenAI-compatible 接口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零第三方运行时依赖，仅用原生 fetch 与 Node.js 内置模块
- examples/minimal-loop.ts：约 100 行的单文件极简入门版
- src/ 完整核心约 800 行，含 Agent Loop、Token 阈值摘要压缩、危险命令分级
- 默认对接 OpenAI-compatible /chat/completions 接口，示例覆盖 DeepSeek 与本地 Ollama

## 适用场景

- 学习 Agent Loop、工具调用与上下文压缩的原理实现
- 以 minimal-loop.ts 为起点动手写自己的第一个 Code Agent
- 更换 BASE_URL/MODEL 接入自有或本地模型运行终端编码助手

## 场景标签

`编码 Agent` `教程课程` · 领域:编码与开发

## 证据(README 行号)

> L5: > 本仓库是一个面向 Agent 开发初学者的教学项目仓库。
> L15: `mini-claude-code` 是一个极简的 Code Agent 教学项目。它不依赖任何第三方运行时库，仅使用原生 `fetch` 与 Node.js 内置模块，在终端内提供代码读取、局部编辑、文本搜索、Shell 执行与

## 星数曲线

```mermaid
xychart-beta
    title "minorcell/mini-claude-code 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-12-09", "2026-12-18"]
    y-axis "stars" 70 --> 73
    line [71, 72, 72]
```

2026-11-19 71 → 2026-12-18 72（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 low · 依据 README sha `ddcd12f35719` · [字段定义](../../DATASET.md)*
