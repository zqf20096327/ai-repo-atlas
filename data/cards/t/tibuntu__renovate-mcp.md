# tibuntu/renovate-mcp

⭐ 14 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/tibuntu/renovate-mcp) · 个人维护

**帮开发者交互式设计 Renovate 配置的 MCP 服务器**

一个 MCP 服务器，指向本地仓库或平台仓库后，由 LLM 协助读取、校验、预览和保存 renovate.json。提供 19 个工具、7 个资源与 5 个工作流 prompt：离线展开/注释 preset 链、按意图检索 preset、预览自定义 manager、schema 校验加语义 lint、dry-run 预览将生成的 PR、原子写回并保留注释与键序。Renovate 作为运行时依赖内置打包（约 350MB），离线工具无需 token；远程 dry-run 需按平台配置 token。仅支持 Linux/macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个工具覆盖配置读取、preset 展开、校验、lint、dry-run 与原子写回
- 多数工具离线运行，不 spawn Renovate、无需 token
- dry_run 报告可做语义 diff、归因到 packageRules、解释依赖未更新原因
- 5 个工作流 prompt 打包完整工具调用序列

## 适用场景

- 为新仓库交互式生成并验证 Renovate 配置
- 排查 Renovate bot 升级后配置的迁移与兼容问题
- 在运行 Renovate 前预览它将打开哪些 PR

## 场景标签

 · 领域:开发者工具/依赖管理

## 证据(README 行号)

> L8: An MCP server for designing Renovate configurations interactively. Point it at a local repo (or, as a shared service
> L33: Nineteen tools, seven resources, and five workflow prompts. Each tool name below links to its full reference in `do
> L79: Renovate ships bundled — the `renovate` package is a runtime dependency, so `validate_config`, `dry_run`, and `writ

## 星数曲线

```mermaid
xychart-beta
    title "tibuntu/renovate-mcp 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `dc8407cfb37d` · [字段定义](../../DATASET.md)*
