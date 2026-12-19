# the-ptf/milagre

⭐ 30 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/the-ptf/milagre) · [官网](https://milagre.dev) · 组织维护

**桌面应用：多端应答与审批本地运行的编码 Agent**

开源桌面应用（Electron + Vite），在本机运行 Claude Code、Codex、Kiro、Antigravity 等 Agent，每个 Chat 独占一个 Git Worktree 并带 PR 与检查。Agent 需要审批或回答时通过桌面与手机（iPhone/Android）通知触达用户；支持每 Chat 的权限模式（Ask/Auto/Full）与检查点回滚、Project 关联委派、构建服务器与本机 Chat 汇聚。不提供托管推理，需登录用户自己的 provider 账号。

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

- 每个 Chat 独立 Git Worktree，附 PR 与检查
- 桌面与手机双端接收 Agent 审批请求并回复
- Ask/Auto/Full 权限与检查点回滚
- Agent 间通过关联 Project 互相委派

## 适用场景

- 出门时用手机审批本地编码 Agent 的操作
- 并行开多个 Chat 各自在独立 Worktree 工作
- 把构建服务器上的 Agent 会话收进同一侧边栏

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Milagre is a free, open-source desktop app that runs Claude Code, Codex, Kiro and Antigravity on your computer, each
> L12: - **Any agent you already pay for.** Pick the provider and model per Chat.

## 星数曲线

```mermaid
xychart-beta
    title "the-ptf/milagre 星数(近 12 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 16 --> 31
    line [17, 19, 20, 21, 23, 25, 26, 27, 28, 29, 30, 30]
```

2026-11-20 17 → 2026-12-19 30（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `63ed87358e92` · [字段定义](../../DATASET.md)*
