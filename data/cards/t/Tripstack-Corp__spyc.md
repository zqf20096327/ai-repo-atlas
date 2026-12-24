# Tripstack-Corp/spyc

⭐ 24 · Rust · BSD-3-Clause · 推送 2026-12-23 · [GitHub](https://github.com/Tripstack-Corp/spyc) · 组织维护

**面向编码 agent 的终端工作区：文件管理器与共享上下文**

用 Rust 编写的终端工作台，将编码 agent 运行在标签页中，旁边是键盘驱动的文件管理器；通过本地 MCP 连接让 agent 读取光标位置、已选文件、暂存状态与 worktree 信息，无需手动粘贴路径，`gf` 可跳转到 agent 提及的文件。每个 agent 标签独立进程运行，断开 SSH 后可 attach 恢复；标签用红点与桌面通知提示哪个 agent 在等待用户。支持 macOS 13+ 与 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过本地 MCP 让 agent 读取光标、选中的文件、暂存与 worktree 状态
- 每个 agent 标签独立进程，detach 后 spyc attach 恢复会话
- 标签红点与桌面通知提示等待中的 agent
- Claude Code、Codex、Antigravity、zot 开箱支持，任意终端程序可在标签中运行

## 适用场景

- 在终端里同时管理多个编码 agent 会话
- 让 agent 直接基于我选中的文件回答问题而无需粘贴路径
- SSH 断开后恢复正在运行的 agent

## 场景标签

 · 领域:开发者工具/编码 agent 基础设施

## 证据(README 行号)

> L5:  A terminal workspace for coding agents, built around a file commander you share.
> L22: - **They see your working set.** Over a local MCP connection an agent asks spyc what the cursor is on, which files 

## 星数曲线

```mermaid
xychart-beta
    title "Tripstack-Corp/spyc 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-03", "2026-12-10", "2026-12-24"]
    y-axis "stars" 19 --> 25
    line [20, 21, 22, 24, 24]
```

2026-11-25 20 → 2026-12-24 24（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `25d6aadd4b6a` · [字段定义](../../DATASET.md)*
