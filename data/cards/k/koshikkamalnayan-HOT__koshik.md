# koshikkamalnayan-HOT/koshik

⭐ 3 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/koshikkamalnayan-HOT/koshik) · [官网](https://koshikkamalnayan-hot.github.io/koshik/) · 个人维护

**本地零密钥的防御性安全 AI 技能包：MCP 服务器 + 实时 CLI + 仪表板**

面向防御性安全审计的本地工具包，无需 API key、不上传代码：内置实时守护（保存文件即捕获密钥、危险 sink、CORS 回归、SQL RLS 缺口）、零依赖 stdio MCP 服务器（5 个只读/预览工具）、6 引擎编排器（Opengrep、Semgrep CE、Gitleaks、OSV-Scanner、Trivy 去重汇总）、AI/MCP 配置审计（BiDi 走私、硬编码 token、未固定 npx 等）、审批门控的自动修复，以及本地 Next.js 仪表板（趋势图、SARIF/Markdown/PDF 导出）。通过 koshik init 一条命令接入 6 种 AI IDE，附 8 个安全审计 playbook。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖 stdio MCP 服务器，暴露 5 个只读/预览工具
- 实时守护：文件保存即拦截密钥、危险 sink、CORS/RLS 问题
- 6 引擎编排去重 + AI/MCP 配置审计（BiDi/Unicode 走私、MCP 密钥）
- 审批门控自动修复（--dry-run 预览、原子写入、复扫验证）

## 适用场景

- 在 Cursor/Claude Code 等 IDE 中实时拦截密钥泄露与不安全代码
- 审计项目的 MCP/agent 配置是否含注入或凭据泄露风险
- 本地执行 OWASP Top 10 静态扫描并导出 SARIF/PDF 报告
- PR 差异化安全审查与最小化修复模板

## 场景标签

`代码审查` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L3: **100% Free, Local-First Defensive Security AI Skill Pack, Real-Time CLI, Native MCP Server & Command Center — Zero 
> L22: 3. **Zero-Dependency Native `stdio` MCP Server (`koshik mcp`)** — Standards-compliant JSON-RPC 2.0 MCP server expos
> L96:   IDEs["AI IDEs & Agents (Antigravity, Cursor, Claude Code, Windsurf, Copilot, Codex)"] -->|stdio JSON-RPC 2.0| MCP

## 星数曲线

```mermaid
xychart-beta
    title "koshikkamalnayan-HOT/koshik 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `060372a35770` · [字段定义](../../DATASET.md)*
