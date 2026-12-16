# reporails/cli

⭐ 142 · Python · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/reporails/cli) · [官网](https://reporails.com/) · 组织维护

**为 coding agent 的指令文件提供诊断与评分的 CLI**

面向使用 AI coding agent（Claude Code、Codex、Copilot、Cursor、Antigravity 等）的开发者的指令系统诊断工具：对 agentic 指令文件按 120+ 规则、6 个规则包进行检查，输出 Quality 评分与整改建议；提供 xray 本地页面查看 Claude Code 会话上下文窗口占用，可安装为 Claude Code/Codex 插件并经 MCP 连接，支持 GitHub Actions 在 PR 中做回归检查。分析模型约 275 MB 在本地运行。免费匿名 5 次/小时，Pro 订阅解锁自动改写与完整修复细节。License 为 BUSL 1.1，三年后转 Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 120+ 规则、6 个规则包对指令文件做静态检查并给出 Quality 评分
- xray 从 Claude Code 本地 transcripts 生成上下文窗口占用视图
- npx/uvx 免安装运行，支持 CI（GitHub Action，strict/min-score 门禁）
- MCP 服务器与 Claude Code/Codex 插件集成

## 适用场景

- 在 PR 中拦截指令质量的回归（模糊指令、跨文件重复）
- 审查 Claude Code 会话上下文窗口被什么占用
- 为团队统一维护 agent 指令文件并持续评分

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: > **AI Instruction Diagnostics for coding agents. Validates the entire agentic instruction system against 120+ rules
> L46: Puts `ails` on your PATH, installs the reporails plugin into Claude Code and Codex when they are on your machine, a

## 星数曲线

```mermaid
xychart-beta
    title "reporails/cli 星数(近 19 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16"]
    y-axis "stars" 113 --> 144
    line [115, 116, 117, 120, 126, 127, 128, 129, 131, 132, 134, 136, 137, 138, 139, 140, 141, 142, 142]
```

2026-11-17 115 → 2026-12-16 142（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5da33ad2804e` · [字段定义](../../DATASET.md)*
