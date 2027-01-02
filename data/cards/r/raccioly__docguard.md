# raccioly/docguard

⭐ 37 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/raccioly/docguard) · [官网](https://www.npmjs.com/package/docguard-cli) · 个人维护

**AI 辅助开发的文档漂移检测与规范校验 CLI**

DocGuard 是 Canonical-Driven Development（CDD）的执行工具：以文档为源，校验其与代码的一致性，检测漂移、给规范打分，并把每条失败转成供 agent 使用的修复提示。核心检查是确定性的，只报告可证明的差异，不改写人工写下的需求。分发形式包括 npm 包、PyPI 包装器（需 Node.js 18+）、Docker MCP 服务器、pre-commit 钩子、GitHub Action、GitLab CI 组件与 Homebrew formula，并作为 GitHub Spec Kit 的社区扩展校验其生成的 spec/plan/tasks 文件。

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

- 确定性漂移检测：将文档声明与代码/OpenAPI 证据比对，失败项转为 agent 修复提示
- 机械修复（fix --write 无 AI）与 agent 修复（diagnose 生成提示）双轨分类
- 提供 14 个只读工具的 MCP 服务器，支持 Claude/Cursor 等 MCP 客户端
- Spec Kit 社区扩展，按阶段校验 spec.md/plan.md/tasks.md 的结构

## 适用场景

- AI 辅助开发中防止文档与代码脱节（漂移检测）
- 在 CI/pre-commit 中把文档校验设为合并门禁
- 为编码 agent 生成规范的修复提示并验证其修改
- Spec Kit 流程中校验生成的规范文档质量

## 场景标签

 · 领域:开发者工具/文档治理

## 证据(README 行号)

> L5: > **The enforcement tool for Canonical-Driven Development (CDD).**
> L131: - **MCP** (Claude, Cursor, any MCP client) — `claude mcp add docguard -- npx -y docguard-cli mcp`; 14 read-only to
> L197: DocGuard is a community extension for GitHub's **Spec Kit** framework. Spec Kit **creates** specs with slash comma

## 星数曲线

```mermaid
xychart-beta
    title "raccioly/docguard 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-18", "2027-01-01", "2027-01-02"]
    y-axis "stars" 33 --> 38
    line [34, 35, 36, 37, 37]
```

2026-12-04 34 → 2027-01-02 37（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8faf7dc933e4` · [字段定义](../../DATASET.md)*
