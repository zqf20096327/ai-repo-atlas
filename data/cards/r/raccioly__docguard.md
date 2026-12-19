# raccioly/docguard

⭐ 36 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/raccioly/docguard) · [官网](https://www.npmjs.com/package/docguard-cli) · 个人维护

**AI 辅助开发中规范文档的校验与漂移检测 CLI**

DocGuard 实现规范驱动开发（CDD）的文档执行层：读取项目文档并与代码比对，检测漂移、校验 Spec Kit 生成的 spec/plan/tasks 结构，按机械修复与需 Agent 判断的修复两类标注问题，并为 Agent 生成修复提示。分发形态包括 npm 包、PyPI 包装器（需 Node.js 18+）、GHCR 容器镜像的 MCP 服务器、GitHub Action、pre-commit 钩子、Homebrew 与 GitLab CI 组件。检查是确定性的；未声明的语句标记为 unchecked。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- diagnose→Agent 修复→guard 验证的文档修复循环，失败转为修复提示
- 机械漂移由 fix --write 确定性自动修复，无需 AI
- 作为 GitHub Spec Kit 官方社区扩展，校验 spec.md/plan.md/tasks.md 与 FR/SC/T ID
- 提供 MCP 服务器（只读、stdio 传输）与 pre-commit/GitLab CI/Homebrew 等多种集成

## 适用场景

- CI 中强制校验规范文档质量并阻断漂移合入
- 让编码 Agent 按 diagnose 输出的提示修复文档
- 管理 Spec Kit 项目从 specify 到 implement 各阶段的文档结构
- 审计 AWS AI-DLC 工作区中的可追溯性缺口

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L38: DocGuard enforces **Canonical-Driven Development (CDD)**. In CDD, the documentation is the source of truth, not an 
> L130: - **MCP** (Claude, Cursor, any MCP client) — `claude mcp add docguard -- npx -y docguard-cli mcp`; read-only tools
> L146: diagnose  →  AI reads prompts  →  AI fixes docs  →  guard verifies

## 星数曲线

```mermaid
xychart-beta
    title "raccioly/docguard 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-12-12", "2026-12-18", "2026-12-19"]
    y-axis "stars" 33 --> 37
    line [34, 35, 36, 36]
```

2026-11-20 34 → 2026-12-19 36（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `f7f9706ec96b` · [字段定义](../../DATASET.md)*
