# pivoshenko/kasetto

⭐ 220 · Rust · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/pivoshenko/kasetto) · [官网](https://kasetto.dev) · 个人维护

**给开发团队声明式管理 AI agent 环境的 Rust CLI**

以单个 YAML 声明 skills、commands、subagents、MCP、instructions 与 plugins 五类资产，同步到 Claude Code、Cursor、Codex 等 20 余个 agent 的原生目录并生成 lock 文件保证可复现；支持 extends 组合全局/团队/项目配置，从 GitHub、GitLab、Gitea 等公共或私有仓库拉取，同步时通过 ${kst_...} 占位符从环境变量、1Password、Vault 等注入密钥且不落盘。Rust 编写，单静态二进制，提供 kst audit 基于 skills.sh 与 OSV 的安全检查。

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

- 一份 YAML 声明五类资产，transforms 成各 agent 原生格式并自动合并
- lock 文件与 --locked/--update 模式实现可复现同步（类 cargo/uv 风格）
- 从 GitHub/GitLab/Bitbucket/Codeberg/Gitea/自托管实例拉取私有仓库
- 密钥占位符机制支持 1Password/Vault/AWS/GCP/Azure 等 10 种来源且不写入 lock

## 适用场景

- 让团队所有成员一条命令获得一致的 agent 环境
- 在 Claude Code 与 Cursor 等 agent 之间迁移 skills 配置
- CI 中用 --locked 校验环境版本一致
- 集中管理 MCP 服务器的 token 注入而不提交明文

## 场景标签

 · 领域:开发者工具/AI agent 环境

## 证据(README 行号)

> L25: Kasetto is a **community-first** project that solves a different problem: **declarative, reproducible AI environmen
> L27: - **Declarative**: skills, commands, subagents, MCPs, instructions, plugins, and agents in one YAML file. Apply glo
> L196: ## Supported Agents

## 星数曲线

```mermaid
xychart-beta
    title "pivoshenko/kasetto 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-26", "2026-12-06"]
    y-axis "stars" 211 --> 221
    line [212, 216, 217, 218, 219, 220, 220]
```

2026-11-06 212 → 2026-12-06 220（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3531af342207` · [字段定义](../../DATASET.md)*
