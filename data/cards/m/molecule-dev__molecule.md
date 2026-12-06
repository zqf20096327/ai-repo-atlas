# molecule-dev/molecule

⭐ 45 · TypeScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/molecule-dev/molecule) · [官网](https://www.molecule.dev/) · 组织维护

**面向 AI 编码代理的可组合全栈 npm 包库，一行换供应商**

由 1,900+ 个 Apache-2.0 的 @molecule/* 包组成的 JavaScript/TypeScript 全栈包库，每个能力（auth、数据库、支付、邮件、AI、搜索等 80+ 类别）都藏在抽象接口后，通过 bond 机制在 src/bonds/ 中接线供应商，换供应商只改 import 不改调用代码。提供 mlcl CLI（search/add/swap/create/check）、molecule MCP 服务器与 molecule.dev IDE（内置 Synthase agent）。运行 npx mlcl setup 可为 Claude Code、Cursor 等编码代理一次性配置 MCP 服务器、技能与约定。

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

- 1,900+ 个 @molecule/* 包，全部发布在 npm，Apache-2.0 许可
- bond 系统将供应商接线集中在 src/bonds/，npx mlcl swap 一行换供应商
- 每个包的 README 从源码 JSDoc 生成，保证文档与代码一致
- npx mlcl setup 为多种编码代理注册 MCP 服务器与约定

## 适用场景

- 在已有 JS/TS 项目中按能力查找并一键接入 auth、支付、数据库等包
- 让 AI 编码代理优先复用现成包而不是手写通用能力
- 更换数据库或邮件供应商而不改动应用代码
- 从模板或文字描述生成完整 Express + 前端项目并随时导出

## 场景标签

 · 领域:开发工具/全栈框架

## 证据(README 行号)

> L12: - **What it is.** An open-source library of 1,900+ composable `@molecule/*` packages for JavaScript and TypeScript 
> L57: AI coding tools work best with clean, consistent, well-documented codebases. Molecule is an AI-first composable pac

## 星数曲线

```mermaid
xychart-beta
    title "molecule-dev/molecule 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-11-19", "2026-12-06"]
    y-axis "stars" 43 --> 46
    line [44, 45, 45]
```

2026-11-06 44 → 2026-12-06 45（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `d40036bd84e3` · [字段定义](../../DATASET.md)*
