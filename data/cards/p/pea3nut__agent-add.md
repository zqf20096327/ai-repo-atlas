# pea3nut/agent-add

⭐ 27 · TypeScript · MPL-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/pea3nut/agent-add) · 个人维护 · 中文 README

**为 Claude Code、Cursor 等 AI 编码工具一键安装 MCP/Skills/命令/子代理的 CLI**

一个 npm CLI 工具，统一各 AI 编码工具的配置差异（Cursor 用 .cursor/mcp.json、Claude Code 用 .mcp.json、Codex 用 TOML 等），以单条命令将 MCP 服务器、Skill 目录、Prompt/规则文件、Slash Command、Sub-agent 五类资产安装到 20+ 个受支持的宿主工具中。支持项目级与用户级（--global）两种安装范围、Pack 清单批量安装、Git URL 稀疏检出（支持 @ref 分支/tag/commit）、资产名自动推断、幂等写入与 --overwrite 覆盖。需 Node.js v18+，经 npx 直接运行，另提供面向资产开发者的文件格式规范。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一安装 MCP、Skill、Prompt、Slash Command、Sub-agent 五类资产到 20+ 种 AI 工具
- 项目级与 --global 用户级两种安装范围
- Pack 清单批量安装与 Git 稀疏检出（支持分支/tag/commit）
- agent-add/<host>/<key> 子代理 frontmatter 可为不同宿主指定不同配置

## 适用场景

- 一套 MCP/Skills 配置分发到团队使用的多种 AI 编码工具
- 用 pack 清单批量安装多个 MCP 服务器
- 为资产开发者按统一文件格式规范发布 MCP/Skill

## 场景标签

 · 领域:开发者工具/AI 编码工具配置管理

## 证据(README 行号)

> L3: **Install MCP, Skills, slash commands, sub-agents and more into any AI tool like Claude Code, Cursor, etc.**
> L91: Every AI tool has its own config format — Cursor uses `.cursor/mcp.json`, Claude Code uses `.mcp.json`, Codex uses 

## 星数曲线

```mermaid
xychart-beta
    title "pea3nut/agent-add 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-29", "2026-12-03", "2026-12-23"]
    y-axis "stars" 25 --> 28
    line [27, 26, 27, 27]
```

2026-11-24 27 → 2026-12-23 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `862d5e5e6ced` · [字段定义](../../DATASET.md)*
