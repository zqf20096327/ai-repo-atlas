# DollhouseMCP/mcp-server

⭐ 51 · TypeScript · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/DollhouseMCP/mcp-server) · [官网](https://www.npmjs.com/package/@dollhousemcp/mcp-server) · 组织维护

**给 AI 模型管理人格/技能/模板等模块化元素的 MCP 服务器**

开源 MCP 服务器，通过模块化元素（persona、skill、template、agent、memory、ensemble）定制 AI 行为；元素以 Markdown/YAML 文件存于本地 portfolio，可同步到 GitHub 或托管账户。激活元素即改变 AI 的工具访问与权限策略；服务端 Gatekeeper 系统在客户端批准后仍强制执行元素策略。采用 MCP-AQL 将操作收敛为 5 个语义端点以减少 token 占用。本地安装需 Node.js 20/22 及 npm 10+，支持 stdio、Web 控制台与托管 PostgreSQL 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 类模块化元素：persona、skill、template、agent、memory、ensemble
- 服务端 Gatekeeper 权限系统，deny 优先且不可被客户端覆盖
- MCP-AQL 用 5 个语义端点替代数十个独立工具（约 4,300 tokens vs 29,600）
- Dollhouse Skills 与 Claude/Anthropic agent skills 格式的无损双向转换器

## 适用场景

- 为 AI 客户端一键切换不同人格与能力组合
- 通过只读 persona 限制 AI 的操作权限
- 用模板标准化 AI 输出结构（报告/邮件/文档）

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L98: Dollhouse elements are modular building blocks that customize your AI. When you activate a Dollhouse element, you'r
> L123: Most MCP servers expose dozens of individual tools, each consuming context tokens and forcing the LLM to pick the 

## 星数曲线

```mermaid
xychart-beta
    title "DollhouseMCP/mcp-server 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-24", "2026-12-26"]
    y-axis "stars" 46 --> 52
    line [47, 48, 49, 50, 51, 51]
```

2026-11-27 47 → 2026-12-26 51（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ad518afb5770` · [字段定义](../../DATASET.md)*
