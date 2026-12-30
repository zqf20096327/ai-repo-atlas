# frankxai/agentic-creator-os

⭐ 16 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/frankxai/agentic-creator-os) · [官网](https://frankx.ai/products/agentic-creator-os) · 个人维护

**为创作者工作流提供可本地安装的 AI agent 编排技能与安全工具集**

ACOS 是一个公开源码仓库，包含 182 个技能模块、85 个斜杠命令、83 个 agent 配置、9 个 shell 钩子与 32 条激活规则，通过仓库安装脚本部署到 Claude 配置目录（默认 ~/.claude）。安装器支持 --dry-run 预览、逐文件校验以避免覆盖既有配置，目前无自动卸载/回滚。另提供 creator-os-core 插件（五个技能与 /acos 命令）作为最小安装路径，并包含无依赖 Node 脚本的 Nine Generals agent 编译与本地 receipt 校验服务。仓库处于 Wave 0（实验/开发）阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 182 个 SKILL.md 技能模块、85 个命令、83 个 agent 配置，数量由 npm run verify:public-surface 从目录树自动校验
- 支持 claude/cursor/windsurf/gemini/grok/antigravity/generic 等平台的安装脚本
- creator-os-core 插件提供五个实践与 /acos 入口命令
- 本地 receipt 校验服务，支持 POST /check 与 MCP tools/call

## 适用场景

- 为 Claude Code 一键安装成套的创作者技能与命令
- 用 /acos 命令执行安全启动、diff 审查、运行检查等实践
- 搭建九个管理角色式的 agent 编排与每日 CI 漂移检查

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: Verified surface: 176 skill modules, 85 slash commands, 83 agent profiles, 9 shell hooks, 32 activation rules, 7 in
> L14: ACOS is a public source repository of AI workflows that you can install locally.
> L76: The Claude path copies the repository's skill groups, top-level commands, agent profiles, shell hooks, hook configu

## 星数曲线

```mermaid
xychart-beta
    title "frankxai/agentic-creator-os 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-12", "2026-12-30"]
    y-axis "stars" 13 --> 17
    line [14, 16, 16]
```

2026-12-01 14 → 2026-12-30 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `34b2a0e2cf71` · [字段定义](../../DATASET.md)*
