# legeling/PromptHub

⭐ 1,845 · TypeScript · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/legeling/PromptHub) · [官网](https://prompthub.click) · 个人维护 · 中文 README

**给 AI 编程用户本地管理 Prompt/Skill/Agent 资产的工作台**

本地优先的 Electron 桌面应用，把 Prompt、SKILL.md 与 AI 编程规则（Rules）、MCP、Plugin 等资产集中在 SQLite 工作区：三层组织与模板变量、版本历史与回滚、全文搜索；可把同一 Skill 以 symlink/copy 两种模式一键分发到 15+ AI 编程工具目录，并做哈希校验与冲突保护；支持多模型并行测试 Prompt、AI 生成/润色技能；数据经 WebDAV/S3 同步或自部署 Web/Cloudflare Workers 备份快照，另提供独立 CLI 做脚本化管理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Skill 一键分发到 Claude Code、Cursor 等 15+ 平台，symlink/copy 双模式
- Prompt/Skill 版本历史、差异对比与一键回滚
- 多模型并行测试 Prompt，支持文本与图像模型
- WebDAV/S3 同步与自部署 Web 不可变备份快照

## 适用场景

- 在多个 AI 编程工具间同步管理同一套 SKILL.md 资产
- 对同一 Prompt 做版本管理和多模型对比测试
- 在 NAS 或局域网自部署备份，保持数据不出本地
- 用 CLI 批量导入导出和扫描技能仓库

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L31: PromptHub 把你的 Prompt、SKILL.md 和项目级 AI 编程资产放进一个本地工作区。它能把同一份 Skill 一键安装到 Claude Code、Cursor、Codex、Windsurf、Antigravit
> L125: - **一键安装到平台**：Claude Code、Cursor、Windsurf、Codex、Antigravity、Kiro、Kilo Code、Cline、Qoder、QoderWork、CodeBuddy、Trae、Tr

## 星数曲线

```mermaid
xychart-beta
    title "legeling/PromptHub 星数(近 20 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1792 --> 1849
    line [1796, 1818, 1819, 1821, 1824, 1823, 1826, 1827, 1829, 1832, 1833, 1832, 1836, 1840, 1839, 1840, 1842, 1843, 1845, 1845]
```

2026-11-08 1,796 → 2026-12-08 1,845（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `9def39ab6bb6` · [字段定义](../../DATASET.md)*
