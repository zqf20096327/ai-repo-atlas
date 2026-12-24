# DanGuangLT/agy-config

⭐ 3 · PowerShell · MIT · 推送 2026-12-19 · [GitHub](https://github.com/DanGuangLT/agy-config) · 个人维护

**为 Antigravity CLI 提供预配置技能、插件与备份同步的 Windows 安装脚本集**

面向 Windows PowerShell 5.1 的 Antigravity CLI（`agy`）配置安装器：通过 PowerShell 脚本将共享技能与插件装入 `~/.gemini`，来源覆盖 Matt Pocock 技能、Superpowers 工作流插件、Anthropic 工程/设计/文档技能、Cloudflare 安全审计、Chrome DevTools 与 Gemini API 官方市场插件等，全部以锁定 commit/版本安装。支持 GitHub 私有仓库备份与跨机恢复、owner/follower 角色区分、每周 PR 审核式来源更新，以及通过 agy-self-config 技能以对话方式维护配置。仅支持 Windows 10/11。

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

- 一次安装预配置技能与插件，来源均锁定 commit/版本
- GitHub 私有仓库自动备份，新机器同 URL 恢复配置
- owner/follower 机制：每周更新经 PR 审核后分发
- agy-self-config 技能支持对话式维护配置

## 适用场景

- 在 Windows 上为新装的 agy 快速配置一套共享技能与插件
- 在多台机器间同步同一份 agent 配置
- 不手动编辑文件，用对话让 agy 自己维护配置

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A Windows setup for the Antigravity CLI (`agy`), with shared working rules, skills, and plugins.
> L116: The repo also installs its own `agy-self-config` plugin, shared rules, the profile's rules, and eight read-only Gi

## 星数曲线

```mermaid
xychart-beta
    title "DanGuangLT/agy-config 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `98f1cc688bb0` · [字段定义](../../DATASET.md)*
