# pivoshenko/kasetto

⭐ 225 · Rust · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/pivoshenko/kasetto) · [官网](https://kasetto.dev) · 个人维护

**AI agent 环境声明式管理器：用一份 YAML 同步 skills/MCP/指令到多个 agent**

用 Rust 编写的 CLI 工具（命令名 kst），把 skills、commands、subagents、MCP、instructions、plugins 等资产声明在单个 YAML 配置中，支持 extends 继承组合、全局或项目级作用域；同步时转换成各 agent 的原生格式并写入 lock 文件实现可复现，支持从 GitHub/GitLab/Bitbucket 等公共或私有仓库拉取，内置密钥占位符注入（1Password/Vault/AWS 等来源）与安全审计（skills.sh、OSV、deps.dev）。面向使用多个 AI 编码 agent 的个人与团队。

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

- 单一 YAML 声明五类资产，extends 组合实现组织/团队/项目配置同步
- 24 种 agent 的安装路径映射，资产转换为各 agent 原生格式
- lock 文件锁定版本，支持 CI 的 --json 输出与 --locked 校验
- 密钥占位符运行时解析，值不落入 lock 文件

## 适用场景

- 团队内统一分发同一套 agent skills 与指令配置
- 在多个 AI 编码工具间切换而不重建环境
- CI 中锁定校验保证环境一致性
- 为 MCP 配置集中管理 token 而不提交明文密钥

## 场景标签

 · 领域:开发者工具/AI agent 环境

## 证据(README 行号)

> L24: Kasetto is a **community-first** project for a different problem: **declarative, reproducible AI environment manage
> L28: - **Agent-agnostic**: use Claude Code, Cursor, Codex, Windsurf, Copilot, Gemini CLI, or any supported agent, and sw
> L112: Kasetto pulls the skills, installs them into the right agent directory, and records exactly what it installed in `

## 星数曲线

```mermaid
xychart-beta
    title "pivoshenko/kasetto 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-12-07", "2026-12-09", "2026-12-17", "2026-12-18"]
    y-axis "stars" 218 --> 226
    line [219, 220, 221, 223, 224, 225]
```

2026-11-19 219 → 2026-12-18 225（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2371df4c60d2` · [字段定义](../../DATASET.md)*
