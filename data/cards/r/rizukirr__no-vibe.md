# rizukirr/no-vibe

⭐ 55 · Shell · MIT · 推送 2026-12-16 · [GitHub](https://github.com/rizukirr/no-vibe) · 个人维护

**把 AI 编码助手变成自适应私人导师的学习插件**

no-vibe 以插件形式安装到 Claude Code、Codex、OpenCode、Pi、Antigravity 等 AI 编码代理中：通过 /no-vibe 命令启动学习模式，AI 先评估用户水平、确认学习目标，生成可审阅的 ROADMAP.md，按用户偏好的学习方式逐步教学并布置练习。进度保存在 .no-vibe/ROADMAP.md，可跨代理、跨会话续学。学习模式下有写入守卫（hook）阻止代理改写 .no-vibe/ 之外的文件，README 说明该守卫并非沙箱，部分 shell 形式可绕过。需 Node 24 以上或按各代理手动安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 根据用户水平与学习偏好动态调整章节步骤与练习数量
- 进度持久化于 .no-vibe/ROADMAP.md，支持跨代理、跨会话续学
- 写入守卫 hook 限制学习模式下的文件写入范围
- 一条 npx 命令检测 PATH 上的编码代理并批量安装

## 适用场景

- 用 AI 编码代理系统学习新编程主题
- 让教学节奏跟随自己的理解进度而非固定路线
- 在多个 AI 代理之间保持学习进度连续

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: **No-vibe** turns your AI coding assistant into a personal tutor, it teaches at your skill level, adapts to your pre
> L7: Works with Claude Code, Codex, OpenCode, Pi, and Antigravity.
> L39: It finds the coding agents on your PATH (Claude Code, Codex, opencode, Pi and Antigravity), lets you pick which one

## 星数曲线

```mermaid
xychart-beta
    title "rizukirr/no-vibe 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-19", "2026-12-21"]
    y-axis "stars" 48 --> 56
    line [49, 50, 51, 52, 53, 54, 55, 55]
```

2026-11-22 49 → 2026-12-21 55（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cde4b34063aa` · [字段定义](../../DATASET.md)*
