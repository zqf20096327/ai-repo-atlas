# legeling/PromptHub

⭐ 1,852 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/legeling/PromptHub) · [官网](https://prompthub.click) · 个人维护 · 中文 README

**给 AI 开发者集中管理 Prompt、Skill 与 Agent 资产的工作台**

基于 Electron + React + SQLite 的本地优先桌面工具，把 Prompt、SKILL.md 和项目级 AI 编程资产放进统一工作区：Prompt 支持模板变量、全文搜索与自动版本历史；Skill 商店内置 20+ 技能并可一键安装到 Claude Code、Cursor 等 15+ 平台（symlink/copy 双模式）；另含 Rules 管理、MCP/Plugin 管理、多模型并行测试、WebDAV/S3 同步与 .phub.gz 备份。提供独立 CLI 与可 Docker 自部署的 Web 版（仅备份快照，不自动覆盖本地）。安装包需 macOS 签名公证，旧历史包可能提示无法验证。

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

- Skill 一键安装到 Claude Code、Cursor、Windsurf 等 15+ 平台，支持 symlink/copy 双模式
- Prompt 每次保存自动写入历史版本，支持差异对比与回滚
- 同一 Prompt 多模型并行对比测试，支持 OpenAI、Anthropic、Gemini、Azure 及自定义 endpoint
- WebDAV/S3 同步与自部署 Web 不可变快照备份

## 适用场景

- 在多个 AI 编程工具间复用同一套 SKILL.md，免去手动复制粘贴
- 集中管理团队与个人的 Prompt 资产并做版本回滚
- 通过 WebDAV 把 Prompt 库同步到 NAS 或多台设备
- 用 CLI 脚本化批量导入导出与扫描技能仓库

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L31: PromptHub 把你的 Prompt、SKILL.md 和项目级 AI 编程资产放进一个本地工作区。它能把同一份 Skill 一键安装到 Claude Code、Cursor、Codex、Windsurf、Antigravit
> L125: - **一键安装到平台**：Claude Code、Cursor、Windsurf、Codex、Antigravity、Kiro、Kilo Code、Cline、Qoder、QoderWork、CodeBuddy、Trae、Tr
> L149: - 内置 AI 测试，主流国内外服务商都能配（OpenAI、Anthropic、Gemini、Azure、自定义 endpoint 等）

## 星数曲线

```mermaid
xychart-beta
    title "legeling/PromptHub 星数(近 20 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1835 --> 1853
    line [1836, 1840, 1839, 1840, 1842, 1843, 1845, 1848, 1846, 1845, 1846, 1849, 1850, 1849, 1850, 1851, 1849, 1850, 1852, 1852]
```

2026-11-27 1,836 → 2026-12-26 1,852（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `53acdbd103a1` · [字段定义](../../DATASET.md)*
