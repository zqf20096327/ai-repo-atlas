# toniantunovi/lucidshark

⭐ 21 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/toniantunovi/lucidshark) · [官网](https://lucidshark.com) · 个人维护

**AI 生成代码的本地质量门禁工具，集成 MCP 供 AI agent 调用**

本地运行的统一代码质量检查管道，覆盖 linting、类型检查、格式化、安全（SAST/SCA/IaC/容器）、测试、覆盖率与重复代码检测，支持 14 种语言，结果归一化为 JSON/SARIF 等格式。通过 MCP 服务器与 Claude Code、Cursor、Windsurf 集成，并为 Aider 提供 lint hook，输出供 AI agent 直接处理的 --format ai 格式。采用配置即代码（lucidshark.yml）、增量扫描与下载校验（SHA-256 与构建来源证明）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一管道覆盖 lint/类型/安全/测试/覆盖率/重复检测等域
- MCP 服务器与 Claude Code/Cursor/Windsurf 集成，Aider 走 lint hook
- 本地优先：无服务器无 SaaS 账号，本机与 CI 结果一致
- 所有下载工具经 SHA-256 固定校验并附构建来源证明

## 适用场景

- 在 AI agent 写完代码后自动跑质量门禁再让它修复
- 用一套工具替代多个独立 linter 与安全扫描器配置
- 在 CI 中生成 QUALITY.md 质量看板并跟踪趋势

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L13: **The quality gate for agentic engineering.** As AI agents increasingly write production code, LucidShark ensures h
> L23: - **AI-native** - MCP integration with Claude Code, Cursor and Windsurf, plus a lint hook for Aider. Structured fee
> L25: - **Unified pipeline** - Linting, type checking, formatting, security (SAST/SCA/IaC), tests, coverage, and duplicat

## 星数曲线

```mermaid
xychart-beta
    title "toniantunovi/lucidshark 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-18", "2026-12-20"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-21 20 → 2026-12-20 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d6f320ad77f3` · [字段定义](../../DATASET.md)*
