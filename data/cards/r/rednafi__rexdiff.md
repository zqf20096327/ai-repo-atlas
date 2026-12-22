# rednafi/rexdiff

⭐ 85 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/rednafi/rexdiff) · 个人维护

**在 Rex 终端内查看 AI 编码代理改动差异的 CLI 工具**

面向使用 AI 编码代理（如 Claude Code、Codex 类）的开发者的 diff 查看器：在 Rex 终端中开一个窗格展示代理改动，支持 last-turn 范围只看代理最近一轮修改；按 s 键将评审注释粘贴回代理输入框，附文件与行号。安装方式为 brew tap + brew install --cask，随后运行 rexdiff install 完成集成，在代理旁按 Shift+Cmd+R 唤起。提供用户指南、架构文档与测试文档链接，macOS 平台，MIT 许可。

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

- diff 在 Rex 窗格中与代理并排展示，无需切换应用
- last-turn 范围仅显示代理最近一轮的改动
- 按键将评审注释连同文件与行号粘贴回代理输入

## 适用场景

- 在终端里即时查看编码代理改了哪些代码
- 只关注代理最近一轮修改的差异
- 把评审意见直接发回给代理继续迭代

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L4:  Review what your coding agent changed, without leaving Rex.
> L28: - The diff opens in a Rex pane beside the agent, so you don't switch apps.

## 星数曲线

```mermaid
xychart-beta
    title "rednafi/rexdiff 星数(近 19 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 47 --> 88
    line [50, 53, 55, 58, 57, 58, 59, 66, 72, 74, 75, 76, 77, 79, 81, 83, 84, 85, 85]
```

2026-11-23 50 → 2026-12-22 85（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-30 · 置信度 high · 依据 README sha `ee06bce00341` · [字段定义](../../DATASET.md)*
