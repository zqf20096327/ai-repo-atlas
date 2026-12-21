# xuorig/orbital

⭐ 21 · Rust · 推送 2026-12-16 · [GitHub](https://github.com/xuorig/orbital) · [官网](https://xuorig.github.io/orbital/) · 个人维护

**给 AI agent 代码改动做行级评审并回传意见的终端面板**

Rex 终端的评审面板，与 AI agent 并排打开：列出 agent 改动的文件（staged/unstaged/untracked 及新提交），在 diff 行上写评论，按 `S` 将评论连同文件与行号粘贴回 agent 提示框。支持 git worktree 跟随、四种对比基线、已评审标记与未发送评论持久化到 `.git/orbital/review.json`。`R` 可让第二个 agent（claude/codex/agy）做对抗式评审并给出建议。自称早期原型，已在 macOS 配合 Claude Code 使用；依赖 Rex 与 git，支持 Rust 工具链自行编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 在 diff 行级写评论，随文件与行号一起发回 agent
- 支持 Claude Code/Codex/Antigravity 三种评审 agent 及模型/effort 选择
- git worktree 跟随与四种对比基线（start/last review/main/last commit）
- 第二个 agent 的对抗式评审，建议可接受、编辑或忽略

## 适用场景

- 浏览 AI agent 的改动并在具体行上留言
- 把评审意见直接回传给 agent 让其修改
- 用另一个 agent 做交叉评审发现盲点

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: A review pane for the Rex terminal. It opens beside
> L7: Orbital is an early prototype. It has been used on macOS with Claude Code as the

## 星数曲线

```mermaid
xychart-beta
    title "xuorig/orbital 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-15", "2026-12-21"]
    y-axis "stars" 4 --> 22
    line [5, 20, 21, 21]
```

2026-12-09 5 → 2026-12-21 21（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ba302ff56c8d` · [字段定义](../../DATASET.md)*
