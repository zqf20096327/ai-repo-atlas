# necoz-oss/changelog-bot

⭐ 57 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/necoz-oss/changelog-bot) · [官网](https://changelog-bot-docs.vercel.app) · 组织维护

**为开发者从 Git 历史/PR 自动生成 changelog 的 CLI 与 GitHub Action**

@nyaomaru/changelog-bot 将 Git 历史、PR 标题与 GitHub release notes 汇总为可读的 changelog 条目，支持本地预览、写文件或由 GitHub Action 自动开 PR。生成默认为确定性流程，无需 AI key；可选接入 OpenAI、Anthropic、Gemini 或 xAI 改写文案，并支持从 PR/issue 证据生成 WHY 说明（声明为 best-effort，可能有误需人工审查）。当前处于 v0.x 系列，接口可能变动，生产环境建议锁定版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从 Git 历史、PR 标题、release notes 构建 changelog 条目，含 compare 链接与重复版本检查
- 确定性生成无需 AI key；可选 OpenAI/Anthropic/Gemini/xAI 生成
- 以 CLI、composite GitHub Action、reusable workflow 三种形式运行
- 输出目标可配置：dry-run 预览、本地文件或开 PR

## 适用场景

- 发布新版本时自动生成 CHANGELOG.md 并提交 PR
- 本地预览本次 release 的变更条目后再决定发布
- 在 CI 工作流中为多仓库统一 changelog 流程

## 场景标签

 · 领域:开发者工具/自动化

## 证据(README 行号)

> L5: `@nyaomaru/changelog-bot` turns Git history, pull requests, and release notes into a readable changelog entry. Previ
> L28: - Supports `all` and `user` audiences, configurable output destinations, and optional OpenAI, Anthropic, Gemini, or
> L29: - Runs as a CLI, composite GitHub Action, or reusable workflow. See GitHub Actions.

## 星数曲线

```mermaid
xychart-beta
    title "necoz-oss/changelog-bot 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 41 --> 58
    line [42, 43, 44, 45, 46, 47, 49, 50, 51, 52, 53, 54, 55, 56, 57]
```

2026-12-02 42 → 2026-12-31 57（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6d1ff78d0e7d` · [字段定义](../../DATASET.md)*
