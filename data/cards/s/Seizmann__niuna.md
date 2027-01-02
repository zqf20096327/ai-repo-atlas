# Seizmann/niuna

⭐ 6 · Go · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Seizmann/niuna) · [官网](https://niuna.rexio.pro) · 个人维护

**GitHub PR 自动审查机器人：审查、修复、批准、合并皆可设定边界**

以 GitHub App 形式安装的自主 PR 审查代理：PR 打开即自动审查，发布一条汇总评论加最多 10 条带严重级别（Critical/Warning/Suggestion）的内联评论；新提交只做增量复审。默认仅评论，仓库主人可在面板按仓库开启 auto-fix（提交修复）、auto-approve、auto-merge（Pro，需 CI 通过且不绕过分支保护）。提供 review/explain/summary/fix 四个 @ 命令，支持英语与孟加拉语评论，代码与 diff 不存储，仅保留元数据。Free 计划每月 50 次审查、2 个仓库，Paid 每月 9 美元。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- PR 打开即自动审查，新提交增量复审不重复旧评论
- 三个默认关闭的按仓库自治开关：auto-fix / auto-approve / auto-merge
- review/explain/summary/fix 四个 @ 机器人命令
- 代码与 diff 不存储，仅保留元数据；fork PR 只读 diff 不执行代码

## 适用场景

- 让机器人自动审查仓库的每个 pull request 并给出严重级别分级的评论
- 开启 auto-fix 让机器人直接向 PR 分支提交修复
- 在 CI 通过且无 Critical/Warning 时自动批准并合并 PR

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3:  An autonomous GitHub agent for pull requests.
> L4:  Niuna reviews every pull request automatically and posts a summary plus
> L39: - **Automatic review on open** — a pull request is reviewed as soon as it is

## 星数曲线

```mermaid
xychart-beta
    title "Seizmann/niuna 星数(近 3 点)"
    x-axis ["2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-26 5 → 2027-01-02 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a4a8f8d8e893` · [字段定义](../../DATASET.md)*
