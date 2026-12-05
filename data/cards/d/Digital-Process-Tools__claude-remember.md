# Digital-Process-Tools/claude-remember

⭐ 220 · Python · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/Digital-Process-Tools/claude-remember) · 组织维护

**给 Claude Code 等编码 agent 提供跨会话持久记忆的插件**

通过 SessionStart/SessionEnd 等 hook 接入编码 agent 生命周期：自动保存会话，用 Haiku 将其压缩为分层摘要（单行→每日→每周），下次会话启动时把 identity.md、remember.md、now.md 等文件自动注入上下文，无需手动粘贴笔记。面向使用 Claude Code、Codex 或 Antigravity CLI 的开发者。限制：需 Python 3.9+、Bash、jq，Windows 需 POSIX shell 且大部分测试跳过；Antigravity 宿主缺少进程退出信号，无会话末尾冲刷。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- hook 自动保存并经 Haiku 压缩为分层摘要，会话启动自动注入
- 支持 Claude Code、Codex、Antigravity CLI 三个宿主
- /remember 写交接便签、/remember:doctor 输出诊断信息
- 支持外部存储模式与自有 git 远端备份

## 适用场景

- 让 Claude Code 记住昨天的进度和团队约定
- 多会话开发中避免每次重新解释上下文
- 把 agent 的记忆备份到自己拥有的 git 远端

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18: Claude Remember fixes that. It hooks into your coding agent's lifecycle — saving sessions automatically, compressin
> L63: ```
> L92: - Claude CLI (`claude`) with Haiku access

## 星数曲线

```mermaid
xychart-beta
    title "Digital-Process-Tools/claude-remember 星数(近 13 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 201 --> 221
    line [206, 202, 209, 211, 212, 213, 214, 215, 216, 217, 218, 219, 220]
```

2026-11-02 206 → 2026-12-05 220（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7a787f7f6875` · [字段定义](../../DATASET.md)*
