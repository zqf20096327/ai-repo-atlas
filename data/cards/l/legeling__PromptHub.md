# legeling/PromptHub

⭐ 1,849 · TypeScript · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/legeling/PromptHub) · [官网](https://prompthub.click) · 个人维护 · 中文 README

**管理 Prompt/Skill/Agent 资产并一键分发到 AI 工具的工作台**

基于 Electron + React + SQLite 的本地优先桌面应用，把 Prompt、SKILL.md 与项目级 AI 编程资产集中到一个本地工作区。核心机制包括：Skill 商店（内置 20+ 技能、可叠加 GitHub/skills.sh/本地目录来源）与一键分发到 15+ AI 编程工具（symlink/copy 双模式）、Prompt 模板变量与多模型并行测试、每次保存自动写入的版本历史与差异回滚、WebDAV/S3 同步与自部署 Web 快照备份，另提供独立 CLI 用于脚本化管理。数据默认存本地，不上传云端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Skill 一键安装到 Claude Code、Cursor、Codex、Windsurf、Cline 等 15+ 平台，支持 symlink/copy 双模式
- Prompt 与 Skill 自动版本历史，支持差异对比与一键回滚
- WebDAV/S3 同步与自部署 PromptHub Web 不可变快照备份
- 独立 CLI 支持 prompt/skill/mcp/plugin 的脚本化管理与批量导入导出

## 适用场景

- 集中管理散落在各 AI 编程工具目录里的 SKILL.md 与规则文件
- 对同一 Prompt 做多模型并行测试与版本回滚
- 在多台设备间同步 Prompt 与 Skill 资产
- 把 Skill 商店内容批量分发到团队使用的多个 AI 工具

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: 本地优先的 Prompt、Skill 与 AI 编程资产工作台。
> L31: PromptHub 把你的 Prompt、SKILL.md 和项目级 AI 编程资产放进一个本地工作区。它能把同一份 Skill 一键安装到 Claude Code、Cursor、Codex、Windsurf、Antigravit
> L125: - **一键安装到平台**：Claude Code、Cursor、Windsurf、Codex、Antigravity、Kiro、Kilo Code、Cline、Qoder、QoderWork、CodeBuddy、Trae、Tr

## 星数曲线

```mermaid
xychart-beta
    title "legeling/PromptHub 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1825 --> 1852
    line [1827, 1829, 1832, 1833, 1832, 1836, 1840, 1839, 1840, 1842, 1843, 1845, 1848, 1846, 1845, 1846, 1849, 1850]
```

2026-11-18 1,827 → 2026-12-17 1,850（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `fd8e37aca464` · [字段定义](../../DATASET.md)*
