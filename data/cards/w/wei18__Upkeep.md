# wei18/Upkeep

⭐ 18 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/wei18/Upkeep) · [官网](https://github.com/wei18/Upkeep/releases/latest) · 个人维护 · 中文 README

**以技能形式安装的仓库漂移 AI 审计工具，仅输出报告**

Upkeep 以 Claude Code 插件/技能形式安装，向仓库并行派出多组聚焦的 AI 审查者，检测文档过期、规格与实现不一致、孤立资源、约定违规、多语言文档失步等漂移，并以证据与严重度分组报告；全程只输出不改动文件。运行依赖已登录的 claude CLI（Claude Pro/Max 订阅），无需单独 API key；支持本地脚本运行与 GitHub Actions 定时 CI，产出 HTML 报告与持续更新的跟踪 issue。审查者开关与规则可通过 .claude/audit.yml 配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个可开关的聚焦审查者（docs_staleness、code_hygiene、spec_flow、visual_icon、duplicate_orphan、convention、i18n）并行审计
- 仅输出：报告漂移与证据，从不编辑或删除文件
- 复用 Claude Pro/Max 订阅计费，无需单独 API key
- CI 模式产出持久 GitHub 跟踪 issue（upsert 不重复）与 HTML 报告

## 适用场景

- 定时审计仓库中 README/规格文档与代码不一致的漂移
- CI 中生成持续更新的审计跟踪 issue
- 清理孤立资源与重复文件前先获取证据清单

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: **An AI audit crew for your repo, installed as a skill.** Upkeep dispatches focused AI reviewers in parallel to catc
> L36: - Scans a repository and dispatches a team of **focused AI reviewers** in parallel.
> L9: > 💳 **No separate API bill.** Upkeep runs on your existing **Claude Pro/Max subscription** — your logged-in `claude`

## 星数曲线

```mermaid
xychart-beta
    title "wei18/Upkeep 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-26 18 → 2026-12-25 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2eaded17b628` · [字段定义](../../DATASET.md)*
