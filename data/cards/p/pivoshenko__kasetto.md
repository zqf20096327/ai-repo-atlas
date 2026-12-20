# pivoshenko/kasetto

⭐ 225 · Rust · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/pivoshenko/kasetto) · [官网](https://kasetto.dev) · 个人维护

**声明式 AI agent 环境管理器：一份 YAML 管多 agent 的技能与配置**

用 Rust 编写的声明式 AI agent 环境管理工具：将 skills、commands、subagents、MCP、instructions、plugins 统一到一个 kasetto.yaml，通过 kst sync 安装到目标 agent 目录并生成 kasetto.lock 锁文件，借鉴 cargo/uv 的 lock-first 工作流。资产从 GitHub/GitLab/Bitbucket 等仓库拉取，支持私有仓库 token 认证、`${kst_...}` 占位符的密钥注入（对接 1Password/Vault 等）、`extends` 配置继承。安装为单一静态二进制，提供 brew/scoop/cargo 等途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一份 YAML 声明多 agent 的 skills/MCP/commands/subagents/instructions，支持 extends 组合
- kasetto.lock 锁文件保证跨机器、跨成员环境一致，支持 CI 的 --locked/--json
- 密钥占位符注入：对接 1Password/Vault/AWS/GCP/Azure/KeePassXC 等密钥源
- 支持 24 个 agent（Claude Code、Cursor、Codex、Copilot、Gemini CLI 等），内容转换为各 agent 原生格式

## 适用场景

- 团队用一份版本控制的配置同步所有成员的 AI agent 环境
- 在 Claude Code 与 Cursor 等多个 agent 间共享同一套 skills 与指令
- 企业内从私有 Git 仓库分发内部 skills 和 MCP 配置

## 场景标签

 · 领域:开发工具/AI agent 生态

## 证据(README 行号)

> L24: Kasetto is a **community-first** project for a different problem: **declarative, reproducible AI environment manage
> L28: - **Agent-agnostic**: use Claude Code, Cursor, Codex, Windsurf, Copilot, Gemini CLI, or any supported agent, and sw
> L111: Kasetto pulls the skills, installs them into the right agent directory, and records exactly what it installed in `

## 星数曲线

```mermaid
xychart-beta
    title "pivoshenko/kasetto 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-07", "2026-12-09", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 218 --> 226
    line [219, 220, 221, 223, 224, 225, 225]
```

2026-11-21 219 → 2026-12-20 225（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `42c44cfb0ecc` · [字段定义](../../DATASET.md)*
