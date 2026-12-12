# legeling/PromptHub

⭐ 1,848 · TypeScript · AGPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/legeling/PromptHub) · [官网](https://prompthub.click) · 个人维护 · 中文 README

**给 AI 编程用户的一站式 Prompt/Skill/Agent 资产管理工作台**

本地优先的桌面工作台（Electron + React + SQLite），集中管理 Prompt、SKILL.md、Rules、MCP、Plugin 等 AI 编程资产。核心机制包括：把同一份 Skill 以 symlink/copy 两种模式一键安装到 15+ 个 AI 编程工具目录、Prompt 保存时自动写版本历史并支持差异对比回滚、通过 WebDAV/S3 或自部署 Web 做同步与不可变快照备份。内置 AI 测试需自行配置 OpenAI、Anthropic、Gemini 等端点；数据默认存本地，私密文件夹仅应用内隐藏、不加密。另提供需自行打包安装的 CLI 与 Docker 自部署网页版。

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

- Skill 一键安装到 Claude Code、Cursor 等 15+ 平台，支持 symlink/copy 双模式
- Prompt/Skill/Rules 版本历史、差异对比与一键回滚
- 本地优先存储，WebDAV/S3 同步与自部署 Web 不可变快照备份
- 多模型并行测试同一 Prompt，支持文本与图像模型

## 适用场景

- 在多个 AI 编程工具间同步分发同一套 Skill，避免手动复制粘贴
- 管理团队或个人的提示词库并追踪每次修改历史
- 在 NAS/局域网自部署备份，保持数据不出本地

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L31: PromptHub 把你的 Prompt、SKILL.md 和项目级 AI 编程资产放进一个本地工作区。它能把同一份 Skill 一键安装到 Claude Code、Cursor、Codex、Windsurf、Antigravit
> L125: - **一键安装到平台**：Claude Code、Cursor、Windsurf、Codex、Antigravity、Kiro、Kilo Code、Cline、Qoder、QoderWork、CodeBuddy、Trae、Tr
> L149: - 内置 AI 测试，主流国内外服务商都能配（OpenAI、Anthropic、Gemini、Azure、自定义 endpoint 等）

## 星数曲线

```mermaid
xychart-beta
    title "legeling/PromptHub 星数(近 18 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1819 --> 1850
    line [1821, 1824, 1823, 1826, 1827, 1829, 1832, 1833, 1832, 1836, 1840, 1839, 1840, 1842, 1843, 1845, 1848, 1848]
```

2026-11-13 1,821 → 2026-12-12 1,848（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `c6b2e84af9df` · [字段定义](../../DATASET.md)*
