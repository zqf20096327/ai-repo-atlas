# rednafi/rexdiff

⭐ 119 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/rednafi/rexdiff) · 个人维护

**在 Rex 中审查 coding agent 代码改动的 diff 工具**

rexdiff 是面向使用 coding agent 的开发者的 diff 查看工具：agent 编辑文件后，diff 在 Rex 侧边面板打开，无需切换应用；last-turn scope 只显示 agent 最近一轮开始后的改动；按 s 键可将带文件与行号的评论粘贴进 agent 输入框。通过 Homebrew cask 在 macOS 安装，MIT 许可，提供用户指南与架构文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- diff 在 Rex 面板中打开，与 agent 并列显示
- last-turn scope 仅显示最近一轮改动
- 按 s 键将评论（含文件与行号）粘贴到 agent 输入框
- Homebrew cask 安装，macOS 平台

## 适用场景

- 审查 coding agent 对代码文件的修改
- 在 Rex 中不切换应用地查看 diff 并反馈评论
- 让 agent 根据行级评论修复问题

## 场景标签

 · 领域:开发者工具/代码审查

## 证据(README 行号)

> L4:  Review what your coding agent changed, without leaving Rex.
> L24: - The diff opens in a Rex pane beside the agent, so you don't switch apps.
> L26: - Press `s` and rexdiff pastes your comments into the agent's input, each with its file

## 星数曲线

```mermaid
xychart-beta
    title "rednafi/rexdiff 星数(近 21 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 51 --> 125
    line [57, 58, 59, 66, 72, 74, 75, 76, 77, 79, 81, 83, 84, 85, 93, 95, 100, 107, 108, 116, 119]
```

2026-12-02 57 → 2026-12-31 119（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `43f534e51c9f` · [字段定义](../../DATASET.md)*
