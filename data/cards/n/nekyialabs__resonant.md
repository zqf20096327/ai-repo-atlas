# nekyialabs/resonant

⭐ 65 · TypeScript · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/nekyialabs/resonant) · [官网](https://liveresonant.com) · 个人维护

**自托管的常驻 Web UI：在浏览器/手机上继续 Claude Code 会话**

一个 Node 进程内运行 Claude Agent SDK 的 Web 界面，复用 claude CLI 的同一引擎、系统提示与 CLAUDE.md。自动发现本机 ~/.claude/projects 下的会话并在浏览器或手机上恢复（resume），支持分叉（fork）避免并发覆盖、工具调用逐条审批、文件检查点回退编辑、上下文窗口用量展示与压缩标记、Markdown/HTML 导出；围绕聊天提供 Home 页、Routines、Keep，以及 Diff/Terminal/Files/Preview/Agents 等工作台面板。仅面向 Claude Code 生态，无该生态时不可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 发现并恢复本机 Claude Code 会话，支持浏览器与手机接入
- 基于文件检查点的消息回退编辑，可保留或回滚文件改动
- 上下文窗口用量可视化与压缩标记，/context 级明细
- 工作台面板：Diff 评论回传、终端、子代理监控、开发服务器预览

## 适用场景

- 在手机或另一台电脑上接着电脑上未完成的 Claude Code 会话
- 查看并审计 Claude 的每条工具调用、文件 diff 与子代理执行
- 通过 Tailscale 在外网访问家里机器上的编码会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A self-hosted home for you and Claude. Resonant is an always-on web UI that drives Claude Code: it finds the Claude 
> L28: - **One Node process** runs the Claude Agent SDK in-process, the same engine as the `claude` CLI, with the same sys

## 星数曲线

```mermaid
xychart-beta
    title "nekyialabs/resonant 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-13", "2026-11-25", "2026-12-01"]
    y-axis "stars" 59 --> 66
    line [60, 61, 60, 62, 63, 64, 65, 65]
```

2026-10-29 60 → 2026-12-01 65（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `ba64e9e7e18b` · [字段定义](../../DATASET.md)*
