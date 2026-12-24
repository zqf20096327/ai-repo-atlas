# Digital-Process-Tools/claude-remember

⭐ 229 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Digital-Process-Tools/claude-remember) · 组织维护

**为编码 agent 提供跨会话持久记忆的插件**

通过 hook 接入编码 agent 生命周期：会话结束自动保存，经 Haiku 压缩为分层日/周摘要，会话启动时经 SessionStart hook 将 identity/handoff/今日/近 7 天等记忆文件注入上下文。提供 /remember 交接命令与 /remember:doctor 诊断。要求 Python 3.9+、Claude CLI（Haiku 权限）、Bash 3.2+、jq；Windows 需 POSIX shell。面向使用 Claude Code/Codex/Antigravity CLI 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分层压缩记忆：原文→单行摘要→日摘要→周段落，以最少 token 携带上下文
- SessionStart hook 自动注入记忆文件，无需手动提示或复制粘贴
- /remember 生成会话交接笔记，/remember:doctor 输出 hook 触发诊断
- REMEMBER_SUMMARIZER 可选 claude/codex/auto 三种摘要通道

## 适用场景

- 让编码 agent 在新会话中记住昨天的工作与踩过的坑
- 团队约定与个人偏好跨会话保留在 agent 上下文中
- 压缩上下文或结束会话前用 /remember 写交接笔记
- 记忆未出现时用 doctor 排查 hook 与存储路径

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18: Claude Remember fixes that. It hooks into your coding agent's lifecycle — saving sessions automatically, compressin
> L33: On session start, the `SessionStart` hook automatically injects into your coding agent's context:
> L64: /plugin marketplace add Digital-Process-Tools/claude-marketplace

## 星数曲线

```mermaid
xychart-beta
    title "Digital-Process-Tools/claude-remember 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-24"]
    y-axis "stars" 214 --> 230
    line [215, 216, 217, 218, 219, 220, 221, 222, 223, 224, 225, 226, 227, 228, 229, 229]
```

2026-11-25 215 → 2026-12-24 229（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `48f3f557286b` · [字段定义](../../DATASET.md)*
