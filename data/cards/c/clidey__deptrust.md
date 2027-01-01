# clidey/deptrust

⭐ 63 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/clidey/deptrust) · 组织维护

**面向开发者的多生态包版本漏洞检查 CLI 与 MCP 服务器**

deptrust 是一个本地运行的 CLI 与 MCP 服务器，检查 npm、PyPI、crates.io、Go 模块、RubyGems、NuGet、Maven、Packagist 等 13 个生态的包版本已知漏洞。它直接查询公共 registry 与 OSV、GitHub Advisory Database 等通告源并并行请求，输出严重级别与 block/review/allow 建议，附带风险信号（如 72 小时内新发布版本标记 review）、advisory coverage 字段与重试机制。提供 suggest/compare 子命令，安装器可配置 MCP、skill 与 Codex/Claude Code 钩子。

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

- 覆盖 npm、PyPI、crates.io、Go、RubyGems、NuGet、Maven、GitHub Actions 等 13 个生态的漏洞检查
- 并行查询 OSV 与 GitHub Advisory Database，输出 advisory_coverage 字段
- check/suggest/compare 子命令与 block/review/allow 建议机制
- 以 MCP 服务器、skill 与钩子形式集成到 AI agent 工作流

## 适用场景

- 在安装依赖前检查指定版本的已知漏洞
- 为 AI agent 提供包版本安全检查的 MCP 工具
- 查找无漏洞的最新可用包版本（suggest）
- 比较两个版本的风险分数差异（compare）

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: deptrust is a CLI that checks package versions for known vulnerabilities across npm, PyPI, crates.io, Go modules, R
> L14: It runs locally as a CLI and as an MCP server. It calls public package registry and OSV APIs directly; there is no 
> L16: This tool was born out of the frustration that is AI agents constantly using old versions.
> L203: The default installer is guided. It installs the binary, asks which agent integrations to configure, prints the us

## 星数曲线

```mermaid
xychart-beta
    title "clidey/deptrust 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-30", "2027-01-01"]
    y-axis "stars" 61 --> 64
    line [62, 63, 63]
```

2026-12-03 62 → 2027-01-01 63（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `6665a773172f` · [字段定义](../../DATASET.md)*
