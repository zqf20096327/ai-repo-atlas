# pivoshenko/kasetto

⭐ 223 · Rust · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/pivoshenko/kasetto) · [官网](https://kasetto.dev) · 个人维护

**面向 AI agent 用户的声明式环境管理器：一份 YAML 管多 agent 的技能与配置**

以 Rust 编写的命令行工具，把 AI agent 的 skills、commands、subagents、MCP、instructions、plugins 统一在一个 YAML 配置中声明，通过 kst sync 安装到各 agent 的原生目录并生成锁文件以保证跨机器、跨团队的可复现环境。支持从 GitHub/GitLab/Bitbucket 等公开或私有仓库拉取资产，按 `extends` 组合配置，提供 `${kst_...}` 占位符接入多种密钥管理器，并含 kst audit 安全审计与 kst doctor 诊断命令。分发为 macOS/Linux/Windows 单一静态二进制。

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

- 一份 YAML 声明 skills/commands/subagents/MCPs/instructions/plugins，自动转换合并为各 agent 原生格式
- 锁文件机制（kasetto.lock）与 cargo/uv 风格的 add/remove/lock 工作流
- 支持 25 个 agent 的安装路径，私有权 GitHub/GitLab/Bitbucket/Codeberg/Gitea 及自托管实例
- 密钥占位符注入，支持 1Password/Vault/AWS/GCP/Azure/KeePassXC 等外部密钥源

## 适用场景

- 为团队统一分发 agent 技能与指令，新成员一条命令搭好环境
- 在 Claude Code、Cursor、Codex 等多个 agent 之间切换而不重建配置
- 在 CI 中用 --locked 与 --json 校验 agent 环境版本一致性

## 场景标签

 · 领域:AI agent 工具链/开发效率

## 证据(README 行号)

> L25: Kasetto is a **community-first** project for a different problem: **declarative, reproducible AI environment manage
> L29: - **Agent-agnostic**: use Claude Code, Cursor, Codex, Windsurf, Copilot, Gemini CLI, or any supported agent, and sw
> L133: |`kst sync`|Install skills, MCPs, commands, subagents, and instructions, enable plugins, honoring the lock|

## 星数曲线

```mermaid
xychart-beta
    title "pivoshenko/kasetto 星数(近 6 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-26", "2026-12-07", "2026-12-09", "2026-12-15"]
    y-axis "stars" 217 --> 224
    line [218, 219, 220, 221, 223, 223]
```

2026-11-16 218 → 2026-12-15 223（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `3f5158601d6a` · [字段定义](../../DATASET.md)*
