# dokyit/Trek

⭐ 38 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/dokyit/Trek) · [官网](https://trekdesktop.com) · 组织维护

**把多个编码 agent 收进统一收件箱的原生桌面客户端**

用 Rust + GPUI 构建的开源桌面应用，通过 ACP 协议驱动 Claude Code、Codex、OpenCode 等各厂商自带 CLI，用户沿用已有订阅登录，凭据不经中转；同时支持 API key 与本地模型（系统钥匙串保管），并为其提供 read/edit/write/run 工具。核心机制：统一收件箱与审批卡片、每回合变更审查与 git worktree、内置终端/浏览器/iOS 模拟器、iPhone 伴侣端远程审批与操控。覆盖 macOS 13+、Windows 11 x64、Linux（预览版），目前处于 0.x 阶段。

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

- 通过 ACP 驱动十余个编码 agent CLI，另支持任意 ACP agent
- 统一收件箱管理审批、提问与计划，iPhone 及任意手机浏览器可远程处理
- 每回合变更可查看/撤销，支持 git worktree、PR 卡片与内置编辑器
- API 与本地模型（Ollama/LM Studio/llama.cpp MLX）走同一审批门控

## 适用场景

- 同时运行多个编码 agent 并在统一界面审批它们的计划
- 离开电脑时用 iPhone 审批或引导正在工作的 agent
- 把 API 模型和本地模型接入与订阅 agent 相同的工具与审批流程
- 回溯或撤销 agent 已执行的某一回合改动

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  A free, open-source native desktop app that runs your coding agents from one inbox.
> L116: Trek drives each vendor's own CLI, so your subscriptions work as they do in the terminal. Trek never copies or sen
> L134:  + any agent that speaks ACP

## 星数曲线

```mermaid
xychart-beta
    title "dokyit/Trek 星数(近 10 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 18 --> 39
    line [19, 28, 29, 31, 32, 34, 35, 36, 38, 38]
```

2026-11-30 19 → 2026-12-19 38（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `4bc463c4a476` · [字段定义](../../DATASET.md)*
