# xuorig/orbital

⭐ 21 · Rust · 推送 2026-12-08 · [GitHub](https://github.com/xuorig/orbital) · [官网](https://xuorig.github.io/orbital/) · 个人维护

**Rex 终端的 AI agent 代码评审侧栏：读 diff、写行内评论、回传给 agent**

运行于 Rex 终端的 Rust TUI 评审窗格，与 AI agent 并排打开：列出 agent 改动的文件（staged/unstaged/untracked），支持逐行写评论、多种 diff 基线切换（会话起点/上次评审/main/最后一次提交），按键 S 将评论连同文件与行号回贴到 agent 提示框。还可用第二个 agent 做对抗性评审，评审者建议需用户逐条采纳后才会发送。依赖 Rex 与 git，macOS/Linux 可用，官方场景为 macOS + Claude Code；README 标注为早期原型，评审者最多看到约 100 kB 改动、15 分钟超时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 逐行评论并连同文件、行号、原行内容回传给 agent 提示框
- 可用 Claude Code/Codex/Antigravity 中另一 agent 做对抗性评审并给出建议
- 四种 diff 基线切换，已评审文件自动标记并跟踪后续改动
- 评论与建议保存在 .git/orbital/review.json，重开可恢复

## 适用场景

- 在终端里逐行审查 AI agent 写的改动并把意见发回给它
- 让第二个 agent 找第一个 agent 改动的缺陷再人工把关
- 跟踪 agent 在分支上的持续改动，只看上次评审之后的新变化

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: A review pane for the Rex terminal. It opens beside
> L130: Orbital can review with Claude Code's `claude`, with Codex's
> L224: - `src/providers.rs` lists the agents Orbital knows, and finds the ones that are

## 星数曲线

```mermaid
xychart-beta
    title "xuorig/orbital 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16"]
    y-axis "stars" 4 --> 22
    line [5, 20, 21, 21]
```

2026-12-09 5 → 2026-12-16 21（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `c8b236e27d87` · [字段定义](../../DATASET.md)*
