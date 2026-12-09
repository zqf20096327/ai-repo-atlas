# molecule-dev/molecule

⭐ 45 · TypeScript · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/molecule-dev/molecule) · [官网](https://www.molecule.dev/) · 组织维护

**供 AI agent 接线的全栈可换装组件包目录（1900+ 包）**

一个面向 AI 编码 agent 的 TypeScript 全栈组件集：1900+ 包覆盖 150+ 类别，含后端服务、多框架前端、UI、移动端与 CI 等。核心机制是 Core+Bond 模式——能力拆为核心接口与厂商实现，换供应商只改一处 import；配套 `mlcl` CLI 与 MCP server，让 agent 搜索、读文档、安装并接线包，附源码生成的文档以降低模型接错概率。要求 Node.js >= 22，Apache-2.0 许可，可从 molecule.dev 导出项目。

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

- Core+Bond 抽象接口：一行 import 切换供应商（如 PostgreSQL→MySQL→SQLite）
- mlcl CLI 与 MCP server：setup/search/docs/add/swap/check/create 工作流
- React/Vue/Svelte/Solid/Angular/React Native 共享同一核心接口
- 源码生成文档，面向 agent 的接线约定（--inject 写入 src/bonds/）

## 适用场景

- 让 AI 编码 agent 按需为项目添加数据表、订阅支付、邮件等功能
- 以后需要换邮件/数据库供应商时不重写应用
- 用 npx mlcl create 从零搭建一个全栈应用
- 为内部服务按同一契约编写私有 bond

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L147: ## For AI Agents
> L149: Fits almost any JS/TS project (existing or new, B2B SaaS, API, web, mobile, internal tools). Use `@molecule/*` pac

## 星数曲线

```mermaid
xychart-beta
    title "molecule-dev/molecule 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-11-19", "2026-12-09"]
    y-axis "stars" 43 --> 46
    line [44, 45, 45]
```

2026-11-10 44 → 2026-12-09 45（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e0d2dd2c9fd1` · [字段定义](../../DATASET.md)*
