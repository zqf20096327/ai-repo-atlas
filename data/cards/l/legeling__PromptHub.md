# legeling/PromptHub

⭐ 1,878 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/legeling/PromptHub) · [官网](https://prompthub.click) · 个人维护 · 中文 README

**给 AI 编程用户一站式管理 Prompt、Skill 与 Agent 资产的桌面工具**

基于 Electron/React/SQLite 的本地优先工作台，把 Prompt、SKILL.md、Rules、MCP、Plugin 等 AI 编程资产集中管理：Skill 可一键安装到 Claude Code、Cursor、Windsurf 等 15+ 平台（symlink/copy 双模式），Prompt 支持模板变量、全文搜索与自动版本历史；配置多服务商端点后可做多模型并行测试与 AI 生成/润色；数据经 WebDAV/S3 同步或备份到自部署 Web。桌面版覆盖 macOS/Windows/Linux，另有 Docker 自部署网页版与需自行打包的 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Skill 一键分发到 Claude Code、Cursor、Codex、Windsurf、Cline 等 15+ 平台
- Prompt/Skill/Rules 自动版本历史，支持差异对比与回滚
- 多服务商端点配置，同一 Prompt 多模型并行对比测试
- WebDAV/S3 同步与自部署 Web 不可变快照备份

## 适用场景

- 把同一份 SKILL.md 统一安装到多个 AI 编程工具目录
- 管理散落在各项目的 CLAUDE.md、.cursor/rules 等规则文件
- 对同一 Prompt 在多家服务商模型间并行测试对比
- 在 NAS/局域网自部署网页版做备份快照与跨设备访问

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: 本地优先的 Prompt、Skill 与 AI 编程资产工作台。
> L31: PromptHub 把你的 Prompt、SKILL.md 和项目级 AI 编程资产放进一个本地工作区。它能把同一份 Skill 一键安装到 Claude Code、Cursor、Codex、Windsurf、Antigravit
> L125: - **一键安装到平台**：Claude Code、Cursor、Windsurf、Codex、Antigravity、Kiro、Kilo Code、Cline、Qoder、QoderWork、CodeBuddy、Trae、Tr

## 星数曲线

```mermaid
xychart-beta
    title "legeling/PromptHub 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1840 --> 1881
    line [1843, 1845, 1848, 1846, 1845, 1846, 1849, 1850, 1849, 1850, 1851, 1849, 1850, 1852, 1854, 1859, 1874, 1877, 1878, 1878]
```

2026-12-04 1,843 → 2027-01-02 1,878（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `2735cdd1b19c` · [字段定义](../../DATASET.md)*
