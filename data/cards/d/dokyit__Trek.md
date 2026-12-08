# dokyit/Trek

⭐ 31 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/dokyit/Trek) · [官网](https://trekdesktop.com) · 个人维护

**把多个编程 agent 集中到一个收件箱管理的原生桌面客户端**

基于 Rust 与 GPUI 的开源桌面应用，运行 Claude Code、Codex、OpenCode 等 ACP 编程 agent，以及 API 与本地模型，统一收件箱管理线程、审批、计划与子 agent。提供逐回合的文件变更查看与回滚、worktree 分支、PR 卡片、内置编辑器、终端、浏览器等工具面板，并带 iPhone 伴侣应用与手机浏览器遥控，通过 TLS 配对远程审批。macOS/Windows 提供安装包，Linux 为预览版，应用自更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 一个收件箱运行多个 ACP agent，复用用户已有的 CLI 登录凭据
- 四档把关级别与 Plan mode，逐回合查看/撤销 agent 的文件编辑
- iPhone 应用与任意手机浏览器遥控，支持审批、提问、语音输入与停子 agent
- 导入 Claude Code、Codex、OpenCode 的历史记录，支持 worktree 与 PR 卡片

## 适用场景

- 同时管理多个编程 agent 的线程并在一处审批其计划与变更
- 离开电脑时用 iPhone 审批 agent 的提问与计划
- 按回合审查并回滚 agent 对文件的修改
- 用本地模型（Ollama/LM Studio/llama.cpp）配合同一套审批门槛

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  A free, open-source native desktop app that runs your coding agents from one inbox.
> L116: Trek drives each vendor's own CLI, so your subscriptions work as they do in the terminal. Trek never reads or stor
> L152:  API and local models get Trek's own tools (read, edit, write, run) behind the same approval gates.

## 星数曲线

```mermaid
xychart-beta
    title "dokyit/Trek 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-08"]
    y-axis "stars" 18 --> 32
    line [19, 28, 29, 31, 31]
```

2026-11-30 19 → 2026-12-08 31（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `7c5d12a96207` · [字段定义](../../DATASET.md)*
