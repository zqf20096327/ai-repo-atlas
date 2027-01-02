# rednafi/rexdiff

⭐ 120 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/rednafi/rexdiff) · 个人维护

**在 Rex 中审查 coding agent 代码改动的 diff 工具**

rexdiff 是面向 Rex 环境的代码变更审查工具：coding agent 修改文件后，diff 在旁边的 Rex 面板中打开，无需切换应用；支持只显示 agent 最近一轮开始以来的变更范围（last-turn scope），用户可按 `s` 键将带文件与行号的评论粘贴回 agent 输入。提供 macOS 与 Linux 支持，MIT 许可，通过 Homebrew tap 安装，快捷键 Shift + Cmd + R 调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- diff 在 Rex 面板内打开，不切换应用
- last-turn 范围只显示 agent 最近一轮的改动
- 按键将带文件与行号的评论粘贴进 agent 输入

## 适用场景

- 审查 coding agent 每轮修改的代码 diff
- 在不离开终端环境的情况下给 agent 提交修改意见

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L4:  Review what your coding agent changed, without leaving Rex.
> L24: - The diff opens in a Rex pane beside the agent, so you don't switch apps.

## 星数曲线

```mermaid
xychart-beta
    title "rednafi/rexdiff 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 51 --> 125
    line [57, 58, 59, 66, 72, 74, 75, 76, 77, 79, 81, 83, 84, 85, 93, 95, 100, 107, 108, 116, 119, 119]
```

2026-12-04 57 → 2027-01-02 119（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `9749e30dde4b` · [字段定义](../../DATASET.md)*
