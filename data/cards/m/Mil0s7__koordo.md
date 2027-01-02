# Mil0s7/koordo

⭐ 3 · TypeScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/Mil0s7/koordo) · [官网](https://koordo.dev) · 个人维护

**Windows 桌面应用：把多个 AI 编码代理组成协作团队并自动质检**

基于 Tauri 的桌面应用，将 Claude Code、Codex CLI、OpenCode、Qwen Code 等代理 CLI 汇入一个 Discord 风格窗口，按 Coordinator/Programmer/Reviewer 分工协作。质量关卡由应用自身执行 typecheck、lint、test、build（不询问模型），失败回传程序员代理，两轮修复后停止并询问用户。账号走各 CLI 自身登录，Koordo 账号可选；许可证为 PolyForm Shield 1.0.0（source-available），Windows 10/11 为主，macOS/Linux 为早期 alpha。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 应用自身运行 typecheck/lint/test/build 质量关卡，Reviewer 以只读新会话审查变更
- 支持 Claude Code、Codex CLI、OpenCode、Qwen Code、Antigravity、Cursor CLI 及本地 Ollama/llama.cpp 模型混编一队
- 一键发布到 GitHub/GitLab 并部署到 Cloudflare；子代理机制默认关闭
- 共享项目记忆（IDEAS/PROGRESS/KNOWLEDGE/DECISIONS.md）与本地手机远程访问

## 适用场景

- 让多个编码代理协作完成任务并强制通过检查与审查
- 在桌面端统一管理各代理 CLI 的登录、模型与用量成本
- 从手机在同一网络下给代理下发任务和查看进度

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L19: **Koordo is a Windows desktop app that runs Claude Code, Codex, OpenCode and Qwen Code as one team** in a Discord-l
> L25: |Category|Desktop app that coordinates AI coding agents|
> L26: |Agents|Claude Code, Codex CLI, OpenCode, Qwen Code, Antigravity, Cursor CLI, and local Ollama or llama.cpp models 

## 星数曲线

```mermaid
xychart-beta
    title "Mil0s7/koordo 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `4b66d02e7fe8` · [字段定义](../../DATASET.md)*
