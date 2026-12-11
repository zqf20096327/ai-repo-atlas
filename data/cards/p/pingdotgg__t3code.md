# pingdotgg/t3code

⭐ 94,861 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/pingdotgg/t3code) · [官网](https://t3.codes) · 组织维护

**在桌面与手机上统一控制本机编程 agent 的控制面**

T3 Code 是开源的编程 agent 控制面：在本机运行已登录的 agent（Claude Code、Codex、OpenCode 等 ACP agent），用单一界面统一管理线程，可在桌面发起、手机上批准下一步操作。机制包括线程中途切换模型、跨 agent 任务交接、每个线程独立 git worktree、一键 diff 审查与提交/推送/开 PR，支持局域网、Tailscale 或 T3 Connect 远程连接。MIT 许可，但商标与品牌不受许可授予。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 不转售 token，直接驱动用户已登录的 agent 订阅
- 支持 Claude Code、Codex、OpenCode 等及任意 ACP agent
- 桌面/网页/iOS/Android 客户端共享同一服务器上的线程
- 线程级 git worktree 与一键 diff 审查、提交、开 PR

## 适用场景

- 在手机上远程批准电脑上 agent 的执行步骤
- 在同一界面统一管理多个编程 agent 的任务线程
- 让 Claude 与 Codex 在同一任务中协作交接

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  The open-source control plane for coding agents.
> L20: T3 Code runs the coding agents on your machine and gives them one fast interface. Start a thread at your desk, then
> L22: It works with Claude Code, Codex, OpenCode, Grok Build, Antigravity, Kiro, Pi, Muse Code, fx, and any ACP agent. If

## 星数曲线

```mermaid
xychart-beta
    title "pingdotgg/t3code 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 54549 --> 98525
    line [58213, 59455, 60398, 61357, 62745, 64009, 65133, 66299, 67669, 69305, 71373, 74720, 79334, 80856, 82098, 82875, 83811, 85204, 86834, 88214, 89402, 90212, 91061, 92524, 94861, 94861]
```

2026-11-12 58,213 → 2026-12-11 94,861（+36,648）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b9b04ecacc1a` · [字段定义](../../DATASET.md)*
