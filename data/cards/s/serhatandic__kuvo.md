# serhatandic/kuvo

⭐ 77 · Rust · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/serhatandic/kuvo) · [官网](https://kuvo.run/code) · 个人维护

**macOS 原生编码 agent 桌面端：按项目组织会话、多机运行任意模型**

面向开发者的 macOS 原生 GPUI 桌面应用，作为编码 agent 的 harness，引擎为未经修改的官方 opencode 二进制。功能包括：按项目组织会话、Git 变更审查（暂存/提交）、侧栏文件/终端/浏览器、agent 可操作的内置浏览器（Chrome for Testing）、可命名定职的常驻 bots（定时唤醒、群聊、自托管）、SSH 接入其他 Mac/Linux 机器、菜单栏用量与消费展示。限制：需 Apple silicon 与 macOS 26+，许可为 PolyForm Noncommercial，不接受外部 PR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 引擎为官方签名 opencode 二进制，下载后校验 checksum 与代码签名
- bots 具备记忆、定时唤醒与群聊，可部署到自托管服务器
- 通过 agents bridge 并行运行 Claude Code、Codex、Cursor、Grok 等其他编码 agent
- 菜单栏展示 GitHub Copilot、ChatGPT(Codex)、OpenRouter、Z.ai 等账户的额度与消费

## 适用场景

- 在原生桌面端按项目管理编码 agent 会话并审查其 Git 变更
- 让常驻 bot 承担固定任务如保持构建通过或发送晨会摘要
- 通过 SSH 在多台 Mac/Linux 机器间切换 agent 会话与 bots

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: Kuvo Code is a native macOS harness for coding agents that works with any
> L73: - **The engine is opencode itself**: the official, signed `@opencode/cli`

## 星数曲线

```mermaid
xychart-beta
    title "serhatandic/kuvo 星数(近 5 点)"
    x-axis ["2026-11-14", "2026-11-18", "2026-11-20", "2026-11-28", "2026-12-12"]
    y-axis "stars" 73 --> 78
    line [74, 75, 76, 77, 77]
```

2026-11-14 74 → 2026-12-12 77（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `3f62153b2639` · [字段定义](../../DATASET.md)*
