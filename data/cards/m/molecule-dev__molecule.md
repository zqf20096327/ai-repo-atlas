# molecule-dev/molecule

⭐ 45 · TypeScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/molecule-dev/molecule) · [官网](https://www.molecule.dev/) · 组织维护

**供 AI 代理正确装配的可组合全栈组件包目录**

面向 B2B 产品、内部工具与新建应用的组件包集合：1,900+ 包覆盖 150+ 类别，后端基础设施、前端特性、移动端与 CI/CD 均通过 Core+Bond 模式隔离，切换任一供应商只需改一行导入。主要使用方式是将 mlcl CLI/MCP 接入 Claude Code、Cursor 等 AI 编码工具，由代理搜索、安装、装配并跑测试验证；支持 Node.js、Bun、Cloudflare Workers、Deno，另有 Python/Go/Rust 后端分支，项目以 Apache-2.0 发布。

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

- Core+Bond 接口模式，一行导入切换供应商（如数据库包 -postgresql 换 -mysql）
- 提供 mlcl CLI 与 MCP server：搜索、读文档、安装装配、swap、check 验证
- 1,900+ 包覆盖 150+ 类别，含多供应商 LLM、向量搜索、agent workflows 包
- 多运行时分支：Python (FastAPI)、Go、Rust (Axum) 以求跨栈对等

## 适用场景

- 让 AI 编码代理在现有应用中加装数据表、认证、支付等功能
- 通过改一行 bond 导入把邮件从 Mailgun 切到 AWS SES
- 用 npx mlcl create 从选定的包组合脚手架新全栈应用

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: Website · Catalog · CLI & MCP (`mlcl`) · For AI Agents · Apache-2.0
> L50: Works with Claude Code, Codex, Cursor, Copilot, Gemini CLI, OpenCode, and more:
> L168: ## For AI Agents

## 星数曲线

```mermaid
xychart-beta
    title "molecule-dev/molecule 星数(近 3 点)"
    x-axis ["2026-11-11", "2026-11-19", "2026-12-10"]
    y-axis "stars" 43 --> 46
    line [44, 45, 45]
```

2026-11-11 44 → 2026-12-10 45（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `533bfd184109` · [字段定义](../../DATASET.md)*
