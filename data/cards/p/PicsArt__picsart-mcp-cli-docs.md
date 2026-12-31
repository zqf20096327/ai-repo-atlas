# PicsArt/picsart-mcp-cli-docs

⭐ 10 · JavaScript · 推送 2026-11-18 · [GitHub](https://github.com/PicsArt/picsart-mcp-cli-docs) · [官网](https://picsart.github.io/picsart-mcp-cli-docs/) · 组织维护

**Picsart CLI/MCP/SDK 的开发者文档站点与构建流程**

Picsart 官方开发者文档仓库，覆盖 Picsart 生成式 AI CLI、MCP 服务器与 Skills，附 SDK 模型目录（正文写 262 个模型、32 个供应商）。站点用 VitePress 构建，目录数据由 @picsart/ai-sdk 7.0.0 动态拉取生成，提供每日 CI 自动刷新目录、写变更日志、开 PR 并部署到 Pages 的流程，同时生成 llms.txt 供 agent 读取。内容主要面向维护该文档的贡献者，说明本地开发、目录刷新与 Pages/Wiki 双通道发布流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- VitePress 文档站，npm install 后本地开发/构建
- SDK 目录数据自动生成：refresh:catalog 一条命令刷新模型/供应商页
- 每日 CI 工作流自动刷新目录、写 changelog、开 PR 并部署
- 生成 llms.txt（llmstxt.org 格式）供 agent 读取目录

## 适用场景

- 查阅 Picsart CLI 与 MCP 服务的接口与模型目录
- 贡献或维护该文档站点并同步 Wiki 与 Pages
- 为 AI agent 提供 Picsart 模型目录的机器可读索引

## 场景标签

 · 领域:开发者文档/工具文档

## 证据(README 行号)

> L3: Public developer documentation for the **Picsart gen-ai CLI**, the **Picsart MCP server**, and drop-in **Skills** wi
> L48: **Or let CI do it — fully hands-off.** `.github/workflows/refresh-catalog.yml` runs the whole chain

## 星数曲线

```mermaid
xychart-beta
    title "PicsArt/picsart-mcp-cli-docs 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2026-12-31 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `618a879e798c` · [字段定义](../../DATASET.md)*
