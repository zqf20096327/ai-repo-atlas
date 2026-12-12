# legeling/PromptHub

⭐ 1,846 · TypeScript · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/legeling/PromptHub) · [官网](https://prompthub.click) · 个人维护 · 中文 README

**本地优先的 Prompt/Skill/Agent 资产管理工作台**

基于 Electron 的桌面工作台，把 Prompt、SKILL.md、MCP、Plugin 与 Rules 等AI编程资产集中在一个本地工作区管理。核心机制包括：技能商店与一键分发（symlink/copy 双模式安装到 15+ 编码工具平台）、模板变量、FTS5 全文搜索、每次保存自动写入的版本历史与回滚、WebDAV/S3 同步与 .phub.gz 全量备份。数据默认存本地。附带 Docker 自部署网页版（用于备份快照）与单独打包的 CLI。AI 测试与生成功能需用户自行配置模型服务商端点。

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

- Skill 一键分发到 Claude Code、Cursor、Codex 等 15+ 平台，支持 symlink/copy 双模式
- Prompt 与 Skill 的自动版本历史、差异对比与回滚
- WebDAV/S3 同步、自部署 Web 不可变快照备份、.phub.gz 全量备份
- 内置 AI 测试支持多模型并行对比，端点由用户自行配置

## 适用场景

- 集中管理散落在多个 AI 编码工具目录里的 SKILL.md 与规则文件
- 为团队统一分发和更新 Agent 技能资产
- 对同一 Prompt 做多模型对比测试
- 在多台设备间同步并备份 Prompt 库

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `0c783fdfe534` · [字段定义](../../DATASET.md)*
