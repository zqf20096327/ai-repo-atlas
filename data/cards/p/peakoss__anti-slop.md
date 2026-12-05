# peakoss/anti-slop

⭐ 895 · TypeScript · AGPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/peakoss/anti-slop) · 个人维护

**开源维护者的 GitHub Action：自动检测并关闭低质量/AI slop PR**

以 GitHub Action 形式运行的 PR 质量门禁：通过 33 条规则检查 PR 的分支、规模、标题、描述、模板、提交信息、文件改动、用户信号与贡献者历史，达到 max-failures 阈值后可自动评论、关闭并锁定 PR，避免低质量与 AI 生成的 PR 进入评审队列。全部检查通过 GitHub API 以文本方式读取 PR，不执行 PR 代码。56 个选项均可配置，公开仓库的 Owner/Member/Collaborator 默认豁免。当前为 v0，v1.0.0 前可能存在破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 33 条检查规则源自对 130+ 条人工复核的 AI slop PR 的模式归纳
- 56 个可配置项，含 max-failures 敏感度阈值与多类豁免机制
- 检查语言无关，适用于任意编程语言
- 整个 action 运行时间低于 15 秒

## 适用场景

- 开源项目自动拦截 AI 生成的低质量 PR
- 不限制新贡献者参与的前提下过滤 slop 贡献
- 按仓库规范强制 PR 标题、模板与提交格式

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: A GitHub Action that detects and automatically closes low-quality and AI slop PRs. It ships with **33 check rules** 
> L15: Open-source maintainers are drowning in low-quality and AI-generated slop PRs. These PRs undermine real contributio

## 星数曲线

```mermaid
xychart-beta
    title "peakoss/anti-slop 星数(近 20 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 843 --> 899
    line [851, 847, 854, 855, 854, 855, 858, 859, 860, 862, 864, 869, 871, 872, 873, 875, 877, 890, 895, 895]
```

2026-11-02 851 → 2026-12-05 895（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `6019aa589ea8` · [字段定义](../../DATASET.md)*
