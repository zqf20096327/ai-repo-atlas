# snowdreamtech/template

⭐ 14 · Shell · MIT · 推送 2026-12-30 · [GitHub](https://github.com/snowdreamtech/template) · [官网](https://snowdreamtech.github.io/template/) · 组织维护 · 中文 README

**多 AI IDE 协作的项目模板：经 MCP 提供 agent 规则与工作流**

由 SnowdreamTech 维护的项目模板仓库，定位为多 AI IDE 协作的基础模板与单一事实来源。核心机制为零占用架构：AI agent 的指令、规则与工作流通过标准 Model Context Protocol（unirtm mcp）动态提供，而非在仓库根目录写入多个 IDE 专属配置目录。配套 UniRTM 确定性工具链（unirtm.lock 锁定并校验工具版本）、三级质量门（IDE 格式化、本地 Git 钩子、多平台 CI）、Gitleaks/Zizmor/OSV-Scanner/Trivy 安全扫描，以及可复现 DevContainer 与双语文档站。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过标准 MCP（unirtm mcp）向 AI IDE/agent 提供规则与约定，避免提交 50+ 专属配置目录
- unirtm.lock 锁定并 SHA-256 校验 Node.js 等工具链，跨 Linux/macOS/Windows
- 内置 Conventional Commits 校验、格式化与 lint 规则，在 IDE/本地钩子/CI 三处执行
- 安全流水线：Gitleaks 密钥扫描、Zizmor 审计、OSV-Scanner 与 Trivy 依赖扫描

## 适用场景

- 让 Cursor、Claude Code、GitHub Copilot 等多个 AI IDE 共享同一套项目规则
- 为团队提供统一的工具链锁定与质量检查工作流
- 需要密钥扫描与依赖漏洞审计的企业项目脚手架
- 通过 DevContainer 保持云端 IDE 与本地开发环境一致

## 场景标签

 · 领域:开发工具/工程规范模板

## 证据(README 行号)

> L20: An enterprise-grade, foundational template designed for multi-AI IDE collaboration, powered by UniRTM. This reposit
> L24: - **Zero-Footprint AI Integration**: Connects any AI IDE or agent (Cursor, Windsurf, Claude Code, GitHub Copilot, R
> L74: |`unirtm mcp`|AI Agent Server|Starts standard Model Context Protocol server|

## 星数曲线

```mermaid
xychart-beta
    title "snowdreamtech/template 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-27", "2027-01-01"]
    y-axis "stars" 13 --> 17
    line [16, 15, 14, 14]
```

2026-12-03 16 → 2027-01-01 14（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `286755a23dbb` · [字段定义](../../DATASET.md)*
