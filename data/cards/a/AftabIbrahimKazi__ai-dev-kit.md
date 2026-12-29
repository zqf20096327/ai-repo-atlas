# AftabIbrahimKazi/ai-dev-kit

⭐ 16 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/AftabIbrahimKazi/ai-dev-kit) · [官网](https://ai-dev-kit-docs.vercel.app) · 个人维护

**为 AI 编码 agent 提供技能文件与分层编码规范的工具包**

MIT 许可的免费工具包，用于让 AI 编码 agent 在多次会话间保持行为一致并减少 token 消耗。包含 65 个可移植技能文件、覆盖 CSS/HTML/JS/TS/无障碍/SEO/性能/Git/QA 的分层编码规范、25 个可选 slash 命令、20 个以代码形式强制执行规则的 Claude Code mods，以及可选的本地 MCP 服务器、语音合成与回复人设。通过把仓库克隆进项目并让 agent 读取安装，仅复制 markdown 与小型脚本，无构建步骤；安装完成后克隆目录可删除。还提供项目级 code-audit 脚本统计违规并列出具体行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 65 个技能文件按触发词由 agent 判定加载，常驻上下文约 2,200–4,400 tokens
- 20 个 Claude Code mods 以脚本/git hooks 强制执行规则而非依赖技能加载
- install-kit.cli.js 支持 Claude Code/OpenCode/Codex/Antigravity 四种目标及 CLI 全脚本安装
- code-audit 脚本统计全项目违规并定位具体行，供 agent 定向读取

## 适用场景

- 让 AI 编码 agent 在每次会话遵循同一套项目编码规范
- 对旧代码或共享代码做项目级规范审计
- 为 Claude Code/OpenCode 等工具安装可选的本地 MCP 服务器
- 通过廉价模型分工与定向读取降低 token 开销

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Agent skills, optional MCP tools, and layered coding standards for AI-assisted development — Claude Code, OpenCode
> L5: **AI Dev Kit** is a free, MIT-licensed toolkit that makes AI coding agents behave the same way every session and spe

## 星数曲线

```mermaid
xychart-beta
    title "AftabIbrahimKazi/ai-dev-kit 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-29"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-11-30 15 → 2026-12-29 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a680afb645bb` · [字段定义](../../DATASET.md)*
