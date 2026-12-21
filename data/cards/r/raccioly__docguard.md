# raccioly/docguard

⭐ 36 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/raccioly/docguard) · [官网](https://www.npmjs.com/package/docguard-cli) · 个人维护

**为 AI 辅助开发校验并强制执行规范化项目文档的 CLI**

DocGuard 实现 Canonical-Driven Development（CDD）：以文档为唯一事实来源，读取文档声明并与代码比对，检测漂移、校验 spec 结构并给 agent 生成修复提示。分发形态包括 Node.js 核心（npm）、Python 包装器（PyPI，需 Node.js 18+）、GitHub Action、Docker MCP 服务器（只读、stdio 传输、非 root 运行）与 pre-commit/Homebrew/GitLab CI 集成。作为 GitHub Spec Kit 的社区扩展，检查 Spec Kit 生成的 spec/plan/tasks 文件。机械性修复可自动执行，需判断的修复交给 agent；文档明确声明不证明陈述为真、不修改人工写下的需求。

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

- 确定性检查文档与代码的漂移，输出带文件与行号的修复任务
- 29 个 CLI 命令与 14 个只读 MCP 工具，strict 模式默认开启
- 机械修复（fix --write，无 AI）与 agent 修复（diagnose 生成提示）双轨分离
- 多渠道分发：npm/PyPI/Docker/GitHub Action/pre-commit/Homebrew/GitLab CI

## 适用场景

- AI agent 大量写代码后防止文档悄悄过时（drift 检测）
- 在 CI/pre-commit 中以文档质量门禁守住合并
- 为 Spec Kit 项目校验 spec.md/plan.md/tasks.md 结构
- 通过 MCP 让 Claude/Cursor 等 agent 读取与检查文档

## 场景标签

 · 领域:开发者工具/文档治理

## 证据(README 行号)

> L5: > **The enforcement tool for Canonical-Driven Development (CDD).**
> L64: DocGuard reads what your documentation says and checks it against your code. When a statement is wrong, DocGuard gi
> L131: - **MCP** (Claude, Cursor, any MCP client) — `claude mcp add docguard -- npx -y docguard-cli mcp`; 14 read-only to

## 星数曲线

```mermaid
xychart-beta
    title "raccioly/docguard 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-12", "2026-12-18", "2026-12-21"]
    y-axis "stars" 33 --> 37
    line [34, 35, 36, 36]
```

2026-11-22 34 → 2026-12-21 36（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1bd19de40be6` · [字段定义](../../DATASET.md)*
