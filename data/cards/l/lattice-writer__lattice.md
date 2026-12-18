# lattice-writer/lattice

⭐ 614 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/lattice-writer/lattice) · [官网](https://lattice-writer.github.io/lattice/) · 组织维护 · 中文 README

**macOS 本地 LaTeX/Typst 学术写作应用，集成 AI agent**

面向学术写作者的本地优先写作工作区：LaTeX 与 Typst 双支持，源码与 PDF 并排、SyncTeX 双向跳转、视觉模式编辑、arXiv 导出、参考文献核验（Semantic Scholar）、双向 Overleaf 同步与协作评论、版本时间线与 track changes。AI 机制：内置 Agent 面板运行 Claude Code/Codex 等 CLI，或连接 OpenAI/Anthropic 兼容 API 端点（经 Pi 运行），每个修改以 diff 呈现可撤销；应用本身不带模型与订阅。限制：原生应用仅 macOS 14+，Linux/Windows 为实验性 Tauri 版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Agent 面板可运行 Claude Code/Codex/Cursor 等 CLI，或接 OpenAI/Anthropic 兼容端点
- LaTeX 与 Typst 支持，实时 PDF、SyncTeX 双向跳转、LuaLaTeX 段落级实时预览
- 双向 Overleaf 同步：在线状态、聊天、评论、tracked changes
- 参考文献核验按 To fix/To review 等分组并支持逐项或批量修复

## 适用场景

- 在 Mac 上本地写作并编译 LaTeX/Typst 论文
- 让 agent 按批注逐条修改稿件并以 diff 审核
- 与留在 Overleaf 的合作者双向同步协作
- 从模板新建 NeurIPS/ICML/ACL 等会议论文项目

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: A local-first native LaTeX and Typst workspace for macOS, with your papers, your co-authors and an AI agent in the s
> L48: The Agent panel runs Claude Code or Codex, or another agent CLI on your Mac such as Cursor, Antigravity (`agy`), Op
> L50: Lattice comes with no model and no AI subscription of its own.

## 星数曲线

```mermaid
xychart-beta
    title "lattice-writer/lattice 星数(近 21 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 542 --> 620
    line [548, 550, 557, 563, 569, 570, 573, 572, 574, 578, 590, 591, 592, 593, 600, 604, 603, 604, 610, 613, 614]
```

2026-11-22 548 → 2026-12-18 614（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `92ad22aebb93` · [字段定义](../../DATASET.md)*
