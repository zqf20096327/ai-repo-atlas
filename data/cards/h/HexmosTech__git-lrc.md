# HexmosTech/git-lrc

⭐ 1,496 · Go · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/HexmosTech/git-lrc) · [官网](https://hexmos.com/livereview/git-lrc/) · 组织维护 · 中文 README

**在 git commit 时自动运行 AI 代码审查的钩子工具**

git-lrc 通过 git hook 在每次 commit 前对暂存 diff 运行 AI 审查，覆盖 10 个风险类别与 100+ 失败模式。审查结果在浏览器 UI 中以 GitHub 风格 diff 与行内 AI 评论呈现，并提供 Issue Navigator 按严重度/类别过滤、Summary Deck 幻灯摘要、风险评分视图。支持手动 review/vouch/skip 工作流与面向编码代理和 CI 的 --agent-mode JSON 输出。安装后一次性 setup 绑定 LiveReview 与 Gemini API key，机器级生效。计费按 LOC：每月 30k 免费，Premium 起价 $32/100k LOC。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- commit 时自动触发 AI 审查，无需逐仓库配置
- Issue Navigator 按 10 个风险类别、严重度过滤审查结果
- vouch/skip/agent-reviewed 三种提交前认证机制
- 附 claude-lrc：在 Claude Code 内以 slash 命令运行同一审查流程

## 适用场景

- 在 AI 生成代码合入前拦截凭据泄露、错误处理缺失等问题
- 编码代理产出代码后用 --agent-mode 做非交互审查
- 团队留存每次变更的审查摘要与迭代覆盖记录

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9:  Free, Micro AI Code Reviews That Run on Commit
> L20: **`git-lrc` is your braking system.** It hooks into `git commit` and runs an AI review on every diff _before_ it la
> L24: **At a glance:** 10 risk categories &middot; 100+ failure patterns tracked &middot; every commit scanned automatica

## 星数曲线

```mermaid
xychart-beta
    title "HexmosTech/git-lrc 星数(近 15 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1491 --> 1498
    line [1492, 1493, 1494, 1495, 1494, 1493, 1494, 1495, 1497, 1494, 1493, 1494, 1495, 1496, 1496]
```

2026-11-13 1,492 → 2026-12-12 1,496（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `1a85e6d18bf6` · [字段定义](../../DATASET.md)*
