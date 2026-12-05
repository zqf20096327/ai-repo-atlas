# iAmCorey/kooky

⭐ 657 · Swift · MIT · 推送 2026-11-28 · [GitHub](https://github.com/iAmCorey/kooky) · 个人维护 · 中文 README

**macOS 上为运行 AI 编码 agent 设计的极简终端**

基于 libghostty GPU 渲染的 macOS 终端，MIT 许可、无账号无遥测。核心面向 AI 编码工作流：一键启动 15 种内置编码 agent（Claude Code、Codex、Gemini CLI 等），侧边栏实时显示各 agent 状态点与当前运行工具；支持自定义 agent 命令、SSH 远程工作区、git worktree、会话历史浏览与恢复、保活防休眠、剪贴板安全确认与通知聚合。终端本身不生成 AI 内容，定位是启动、管理与观测这些 agent CLI 的宿主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键启动 15 种内置 agent，跨重启用原 session ID 恢复会话
- 侧边栏 agent 活动指示：运行/等待/失败状态点与工具运行 pill
- Settings→Agents 支持自定义 agent 命令与环境变量（代理端点）
- SSH 远程工作区中在远程机器启动 agent 并上传本地文件

## 适用场景

- 在同一终端里并行管理多个 AI 编码 agent 会话
- 通过 SSH 在远程开发机上启动并查看编码 agent
- 按 worktree 分支隔离，让 agent 改动不干扰主分支运行任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: A minimal modern terminal built for AI coding. Sidebar workspaces; horizontal / vertical split panes; one-click age
> L27: **One-click AI agent sessions.** Pick one from the `+` menu; the agent boots before your first prompt prints. All f

## 星数曲线

```mermaid
xychart-beta
    title "iAmCorey/kooky 星数(近 15 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 653 --> 659
    line [655, 654, 655, 656, 655, 656, 657, 658, 656, 657, 656, 657, 656, 657, 657]
```

2026-11-02 655 → 2026-12-05 657（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `bf824f8d4a03` · [字段定义](../../DATASET.md)*
