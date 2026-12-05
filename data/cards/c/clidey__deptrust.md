# clidey/deptrust

⭐ 62 · Go · MIT · 推送 2026-12-01 · [GitHub](https://github.com/clidey/deptrust) · 组织维护

**检查多生态包版本已知漏洞的 CLI，可作为 MCP 服务器供 agent 调用**

面向 npm、PyPI、crates.io、Go modules、RubyGems、NuGet、Maven 等 13 个生态的依赖漏洞检查 CLI，直接调用公共包注册表与 OSV、GitHub Advisory Database API，本地运行，无托管服务。输出按严重级别给出 block/review/allow 建议、风险分与 advisory coverage 字段；对 72 小时内新发布版本等非 CVE 风险信号标记审查。以 MCP 服务器、skill 与依赖安全 hook 形式集成到 agent 环境，提供引导式安装器与 setup --refresh 维护命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个包生态的已知漏洞检查与 block/review/allow 建议
- 并行查询 OSV 与 GitHub Advisory Database，输出 advisory coverage 字段
- 以 MCP 服务器、skill 与 hook 形式集成 agent 环境，支持 Codex 与 Claude Code
- 提供 npx、Homebrew、go install、Nix、Devbox 多种安装途径

## 适用场景

- 在安装依赖前检查版本是否存在已知漏洞
- 让 AI agent 在选包时通过 MCP 查询漏洞与版本建议
- CI 中通过 GitHub App token 检查 GitHub Actions 引用

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: deptrust is a CLI that checks package versions for known vulnerabilities across npm, PyPI, crates.io, Go modules, R
> L14: It runs locally as a CLI and as an MCP server. It calls public package registry and OSV APIs directly; there is no 
> L16: This tool was born out of the frustration that is AI agents constantly using old versions.

## 星数曲线

```mermaid
xychart-beta
    title "clidey/deptrust 星数(近 3 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-12-05"]
    y-axis "stars" 60 --> 63
    line [61, 62, 62]
```

2026-11-02 61 → 2026-12-05 62（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `70795166917f` · [字段定义](../../DATASET.md)*
