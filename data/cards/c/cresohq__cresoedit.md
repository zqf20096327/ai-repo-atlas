# cresohq/cresoedit

⭐ 41 · Rust · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/cresohq/cresoedit) · [官网](https://edit.creso.dev) · 组织维护

**为 macOS/Linux 开发者提供内置多种 AI 编码 agent 的原生代码编辑器**

以 Rust/GPUI 编写、GPU 渲染的跨平台代码编辑器，无 Electron、非 VS Code 分支。核心机制是在同一聊天界面中接入九个 agent CLI（Codex、Claude Code、Cursor Agent、OpenCode、Pi、Copilot、Qwen Code、Grok 等），可中途切换 provider 或账号；Creso Pilot 按 `agent:ready` 标签逐个处理 GitHub issue 并生成 PR，支持 provider 回退、定时任务与离线语音输入（Whisper）。另提供 Remote Companion 手机端控制、SSH 远程项目、Git/CI 视图与 19 个内置主题。提供 macOS/Linux 下载包与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九个 agent CLI 统一聊天界面，可中途切换 provider 或账号
- Creso Pilot 自动处理 issue 队列并以 PR 收尾，支持 provider 回退
- 逐消息回滚编辑、Changed Files 增删统计、agent 审查并解决合并冲突
- Remote Companion 二维码配对，手机端控制 Pilot 与审批工具权限

## 适用场景

- 在同一编辑器里对比使用多个 AI 编码 agent
- 把带标签的 issue 批量交给 agent 自动实现并开 PR
- 通过手机远程查看和推进 agent 任务
- 在低配或偏好原生应用的机器上做日常代码编辑

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  Run Claude Code and Codex side by side in a native code editor for Linux and macOS.
> L42: - **Bring your own agent.** Nine agent CLIs in one chat UI. Turn on the ones you use, switch provider or account mi
> L87: |Provider|CLI|Multiple accounts|Notes|

## 星数曲线

```mermaid
xychart-beta
    title "cresohq/cresoedit 星数(近 12 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 3 --> 44
    line [6, 8, 9, 13, 15, 18, 32, 37, 38, 39, 40, 41]
```

2026-12-05 6 → 2026-12-21 41（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2a7b0f9e49d7` · [字段定义](../../DATASET.md)*
