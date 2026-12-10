# clidey/deptrust

⭐ 62 · Go · MIT · 推送 2026-12-09 · [GitHub](https://github.com/clidey/deptrust) · 组织维护

**为 AI agent 检查多语言包依赖已知漏洞的本地 CLI**

deptrust 是一个本地运行的 CLI 与 MCP 服务器，检查 npm、PyPI、crates.io、Go、RubyGems、NuGet、Maven、Packagist 等十余个生态的包版本已知漏洞，直接调用公共 registry 与 OSV/GitHub Advisory API，无托管服务。按严重级别输出 block/review/allow 建议，并提供非 CVE 风险信号（如 72 小时内新发布版本）、建议回退版本、版本对比与 JSON 覆盖率字段。面向使用 AI agent 编码的开发者，通过安装器自动注册 MCP、skill 与依赖安全 hook（Codex/Claude Code）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 npm、PyPI、crates.io、Go、Maven 等 13+ 生态的已知漏洞检查
- 以 CLI 与 MCP 服务器形式本地运行，直接查询 OSV 与 GitHub Advisory 数据库
- 输出 block/review/allow 建议与风险信号（新发布版本标记待审）
- 安装器自动注册 MCP、skill 与依赖安全 hook，支持 Codex 与 Claude Code

## 适用场景

- 在 AI agent 安装依赖前拦截存在已知漏洞的包版本
- 在 CI 中用 GitHub App token 做依赖漏洞检查
- 为没有漏洞记录的新发布版本标记人工审查
- 查找某个包最新的无已知漏洞版本

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: deptrust is a CLI that checks package versions for known vulnerabilities across npm, PyPI, crates.io, Go modules, R
> L14: It runs locally as a CLI and as an MCP server. It calls public package registry and OSV APIs directly; there is no 
> L16: This tool was born out of the frustration that is AI agents constantly using old versions.

## 星数曲线

```mermaid
xychart-beta
    title "clidey/deptrust 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 61 --> 63
    line [62, 62]
```

2026-11-11 62 → 2026-12-10 62（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `57fc7371b4d6` · [字段定义](../../DATASET.md)*
