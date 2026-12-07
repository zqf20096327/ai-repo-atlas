# northflank/skills

⭐ 41 · JavaScript · 推送 2026-12-02 · [GitHub](https://github.com/northflank/skills) · [官网](https://northflank.com) · 组织维护

**给编码 Agent 提供部署运维 Northflank 工作负载的技能包**

该仓库是一个面向编码 Agent 的 Northflank 技能/插件，包含服务、任务、addon、预览环境、发布流程、沙箱、GPU 工作负载、域名、密钥、模板、BYOC/BYOK 以及 Northflank API 与 CLI 的指引和参考文档，参考内容从 llms.txt 索引重建。支持通过 nf agent setup 接入 MCP，或以插件/技能形式安装到 Claude Code、Codex、Cursor、OpenCode、Windsurf 等 Agent，也可手动复制到各编辑器的技能目录。安装 CLI 需要 Node.js 22.13.0 或更高版本（排除 26.0.x）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 nf agent setup 一条命令安装技能并连接 MCP，支持 OAuth 登录无需 API token
- 以 Agent Plugins 可移植格式发布，同时提供 Claude Code 插件清单
- 支持 5 种以上编码 Agent 的多种安装途径（CLI、marketplace、npx、手动复制）
- 参考文档由 Northflank llms.txt 索引自动重建并提供更新脚本

## 适用场景

- 让编码 Agent 直接部署镜像到 Northflank 并管理服务
- 为分支创建预览环境并接入 Postgres addon 凭据
- 通过对话编写 Northflank 模板或将工作负载部署到 GPU 节点池

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: An agent skill for deploying, operating, and automating workloads on Northflank. Includes guidance and references fo
> L101: For guided deployments and resource management from your coding agent, connect the Northflank MCP server. Clients 
> L128: - Generated references under `skills/northflank/references/guides/` and `skills/northflank/references/api/` are re

## 星数曲线

```mermaid
xychart-beta
    title "northflank/skills 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-12-07"]
    y-axis "stars" 37 --> 42
    line [38, 39, 40, 41, 41]
```

2026-11-07 38 → 2026-12-07 41（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `0ce27f6d3ef9` · [字段定义](../../DATASET.md)*
