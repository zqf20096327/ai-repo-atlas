# crossoverJie/SkillDeck

⭐ 675 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/crossoverJie/SkillDeck) · [官网](http://crossoverjie.top/SkillDeck/) · 个人维护 · 中文 README

**macOS 桌面 GUI：统一管理多个 AI 代码 agent 的 skills**

面向 macOS 的 SwiftUI 原生应用，用于集中管理 15 种 AI 代码 agent（Claude Code、Codex、Gemini CLI、Cursor 等）的 skills：统一仪表盘展示、skills.sh 与 ClawHub 目录浏览、GitHub 安装与本地导入并自动创建 symlink、SKILL.md 分栏编辑与实时预览、按 agent 分配/全局启停、调用次数统计、远程更新检测。内置 skilldeck skill 支持在终端里用自然语言管理。提供 GitHub Releases 通用二进制、Homebrew cask 与源码构建三种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 15 种 AI 代码 agent 的 skills 统一管理与 symlink 分配
- skills.sh 排行榜与 ClawHub 目录的内置浏览、搜索与过滤
- SKILL.md 分栏编辑器与 markdown 实时预览
- 各 agent skill 调用次数统计与一键更新检查

## 适用场景

- 同时使用多个 AI 代码 agent 时集中管理 skills
- 不再手工编辑 symlink 和 YAML 来安装/分配 skills
- 通过调用统计清理不再使用的 skills
- 在终端里通过自然语言让 agent 管理 skills

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5:  The desktop GUI for managing AI code agent skills on macOS.
> L15: **SkillDeck** is the first desktop GUI for managing skills across multiple AI code agents — Claude Code, Codex, Gem
> L24: - **Multi-Agent Support** — Claude Code, Codex, Copilot CLI, OpenCode, Pi, Cursor, Kiro, CodeBuddy, Trae, Qoder, Wo

## 星数曲线

```mermaid
xychart-beta
    title "crossoverJie/SkillDeck 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 652 --> 680
    line [654, 666, 669, 668, 670, 678, 677, 676, 674, 675, 674, 675, 676, 675, 675]
```

2026-12-03 654 → 2027-01-01 675（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `8283e8ee04e0` · [字段定义](../../DATASET.md)*
