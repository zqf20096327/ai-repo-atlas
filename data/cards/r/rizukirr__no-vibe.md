# rizukirr/no-vibe

⭐ 53 · Shell · MIT · 推送 2026-12-07 · [GitHub](https://github.com/rizukirr/no-vibe) · 个人维护

**把 AI 编程助手变成因人而异的编程导师的插件**

no-vibe 是一个安装到 AI 编程代理（Claude Code、Codex、OpenCode、Pi、Antigravity）中的插件：通过斜杠命令启动学习模式，先评估用户对主题的理解水平、确认学习目标、生成 ROADMAP.md 学习路线，再按用户偏好的学习方式分步教学并提供练习。进度保存在 .no-vibe/ROADMAP.md，可在新会话或切换代理后继续。附写保护钩子，教学期间禁止代理写项目文件（但 README 说明其非沙箱，部分 shell 写入可绕过）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按用户水平与学习方式自适应的教学流程（评估→路线图→分步教学）
- 进度持久化于 .no-vibe/ROADMAP.md，跨会话/跨代理续学
- 写保护钩子限制教学模式下代理的文件写入
- 支持 Claude Code、Codex、OpenCode、Pi、Antigravity 五种代理安装

## 适用场景

- 想系统学习某个编程概念而不是让 AI 直接代写
- 在多个 AI 编程代理之间保持学习进度连续
- 防止学习过程中代理擅自修改项目代码

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L7: **No-vibe** turns your AI coding assistant into a personal tutor. It teaches at your skill level, adapts to your pre
> L9: Works with Claude Code, Codex, OpenCode, Pi, and Antigravity.
> L82: |`/no-vibe [on\|off\|<topic>]`|Learning mode. Use ONLY when `.no-vibe/active` exists at the project root or the use

## 星数曲线

```mermaid
xychart-beta
    title "rizukirr/no-vibe 星数(近 8 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-18", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09"]
    y-axis "stars" 45 --> 54
    line [46, 48, 49, 50, 51, 52, 53, 53]
```

2026-11-10 46 → 2026-12-09 53（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `1b0461cc011f` · [字段定义](../../DATASET.md)*
