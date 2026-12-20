# legeling/PromptHub

⭐ 1,850 · TypeScript · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/legeling/PromptHub) · [官网](https://prompthub.click) · 个人维护 · 中文 README

**给 AI 编程用户的一站式 Prompt/Skill/Agent 资产管理工作台**

基于 Electron + SQLite 的本地优先桌面应用，把 Prompt、SKILL.md 和项目级 AI 编程资产收进一个工作区：Prompt 提供模板变量、全文搜索与版本历史回滚；Skill 商店支持一键分发到 Claude Code、Cursor 等 15+ 平台（symlink/copy 双模式），并可扫描本地已有 SKILL.md 导入；另含 Rules 管理、MCP/Plugin 工作台、多模型并行测试与 AI 生成/润色。数据默认存本地，可经 WebDAV/S3 同步或自部署 Web 备份快照，并提供独立 CLI。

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

- Skill 一键安装到 Claude Code、Cursor、Codex 等 15+ 平台，symlink/copy 双模式
- Prompt/Skill/Rules 版本历史、差异对比与一键回滚
- 内置 AI 测试：同一 Prompt 多模型并行对比，支持自定义 endpoint
- 本地优先存储，WebDAV/S3 同步与自部署 Web 不可变备份快照

## 适用场景

- 在多个 AI 编程工具间统一分发和同步我的 SKILL.md
- 给我的 Prompt 库做版本管理和多模型对比测试
- 用 NAS 自部署 Web 备份资产快照，不让数据出局域网
- 用 CLI 批量导入导出和扫描技能资产

## 场景标签

`提示工程` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L5: 本地优先的 Prompt、Skill 与 AI 编程资产工作台。
> L31: PromptHub 把你的 Prompt、SKILL.md 和项目级 AI 编程资产放进一个本地工作区。它能把同一份 Skill 一键安装到 Claude Code、Cursor、Codex、Windsurf、Antigravit
> L125: - **一键安装到平台**：Claude Code、Cursor、Windsurf、Codex、Antigravity、Kiro、Kilo Code、Cline、Qoder、QoderWork、CodeBuddy、Trae、Tr

## 星数曲线

```mermaid
xychart-beta
    title "legeling/PromptHub 星数(近 20 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1827 --> 1852
    line [1829, 1832, 1833, 1832, 1836, 1840, 1839, 1840, 1842, 1843, 1845, 1848, 1846, 1845, 1846, 1849, 1850, 1849, 1850, 1850]
```

2026-11-21 1,829 → 2026-12-20 1,850（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a484bc2d70f6` · [字段定义](../../DATASET.md)*
