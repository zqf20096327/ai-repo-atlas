# dokyit/Trek

⭐ 38 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/dokyit/Trek) · [官网](https://trekdesktop.com) · 个人维护

**开发者在一个收件箱并行运行多个编码 agent 的桌面应用**

开源原生桌面应用（Rust + GPUI），把 Claude Code、Codex、OpenCode、Cursor、Copilot 及任何 ACP agent 驱动到统一收件箱：线程等待审批（staged threads）、四档把关级别加 Plan 模式、逐轮查看/撤销改动（git 同步回退）、分屏与并排对话、worktree 分支与 PR 卡片、内置终端/浏览器/iOS Simulator。API 与本地模型密钥存系统钥匙串，使用 Trek 自带工具并经同一审批门。手机端可远程审批。桌面端免费无付费计划，iPhone app 基础功能免费，Trek Plus 为可选订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一收件箱运行多个 CLI 编码 agent，复用既有订阅登录且不复制凭据
- 审批门控与 staged threads，任意一轮可编辑/重试/分叉并回退 git 文件
- API 与本地模型接入 Ollama、LM Studio、llama.cpp/MLX，密钥存系统钥匙串
- iPhone/iPad 配套 app 与 Android 浏览器远程，LAN/Tailscale TLS 配对

## 适用场景

- 在多个 CLI agent 与订阅之间切换，不离开一个界面
- 离开电脑时在手机上审批 agent 的计划与执行请求
- 并排运行多线程编码任务，逐轮审查或撤销改动

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  Trek ADE is a free, open-source native desktop app that runs your coding agents from one inbox.
> L72:  Your CLI agents With the logins you already have
> L141: Trek drives each vendor's own CLI, so your subscriptions work as they do in the terminal. Trek never copies or sen

## 星数曲线

```mermaid
xychart-beta
    title "dokyit/Trek 星数(近 10 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-21"]
    y-axis "stars" 18 --> 39
    line [19, 28, 29, 31, 32, 34, 35, 36, 38, 38]
```

2026-11-30 19 → 2026-12-21 38（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a4c7d7e0cbfc` · [字段定义](../../DATASET.md)*
