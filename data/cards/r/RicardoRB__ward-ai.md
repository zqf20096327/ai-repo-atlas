# RicardoRB/ward-ai

⭐ 17 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/RicardoRB/ward-ai) · [官网](https://ricardorb.github.io/ward-ai/) · 个人维护

**为 AI 编码代理提供编辑质量门禁的 CLI：不合规即打回修复**

以单一 Rust 原生二进制与 ward.toml 配置运行的代码质量门禁工具：在 Edit/Commit/Push/CI 四层 profile 上运行 lint、格式化、测试、覆盖率、架构规则、密钥检测与漏洞依赖检查，并将失败结果回传给编码代理自行修复。当前支持 Java/Kotlin、Android、TypeScript/JavaScript、Python、Swift、Rust、C# 项目。规则内置于 Ward 自身，多数检查无需额外安装工具；安装脚本覆盖 Linux/macOS/Windows 多架构。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 四层质量门禁（Edit/Commit/Push/CI），每层为 ward.toml 中的 profile
- 多数检查（lint、格式、架构、密钥、漏洞依赖）内置于 Ward 二进制，无需额外安装工具
- 提供 ward-init/ward-tune/ward-fix 三个 agent skills 协助配置与修复
- 支持 Claude Code、Codex、Cursor 等 10 种编码代理集成

## 适用场景

- 让 AI 代理写码后自动通过测试与 lint 门禁并自行修复失败
- 在 pre-commit/pre-push 钩子和 CI 中复检代理遗漏的问题
- 团队共享同一套架构与安全规则，无论成员使用哪种代理

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: **The quality gate for AI coding agents.**
> L6: Ward checks every change your coding agent makes (lint, format, tests, coverage, architecture,
> L205: **Coding agents:** Claude Code, OpenCode, Codex, Cursor, GitHub Copilot CLI, Gemini CLI, Windsurf,

## 星数曲线

```mermaid
xychart-beta
    title "RicardoRB/ward-ai 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-23", "2026-12-30"]
    y-axis "stars" 9 --> 18
    line [10, 13, 14, 15, 16, 17, 17]
```

2026-12-01 10 → 2026-12-30 17（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `8b558c8856d0` · [字段定义](../../DATASET.md)*
