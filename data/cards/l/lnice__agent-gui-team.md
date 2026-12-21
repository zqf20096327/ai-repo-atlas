# lnice/agent-gui-team

⭐ 3 · JavaScript · 推送 2026-12-08 · [GitHub](https://github.com/lnice/agent-gui-team) · 个人维护 · 中文 README

**把本机 16 个 AI 桌面客户端接成 ACP Agent 团队**

一个 DSH 插件，让 DS Bot 通过 ACP 协议调度本机的 16 个 AI GUI 客户端（Trae、Qoder、豆包、Marvis 等）。通过 CDP 或主进程 inspector 从外部驱动这些无 API、无 CLI 的封闭客户端：向输入框投递任务、从消息流取回答、产物走文件系统交付，GUI 权限确认弹窗转为 Bot 审批卡。仅支持 Windows，对客户端 GUI 版本敏感，需用户自行保持登录态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过外部 CDP 或主进程 inspector 驱动 16 个 AI 桌面客户端
- 产物经文件系统交付，GUI 回图通过扫描 DOM 拿本地路径回流
- GUI 权限确认弹窗经 ACP 反向请求转为 Bot 审批卡

## 适用场景

- 让 DS Bot 群聊里的多个 AI 客户端 Bot 各自认领任务并回复进度
- 对没有 API 和 CLI 的桌面 AI 客户端做程序化派活与收产物

## 场景标签

`GUI 自动化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: 这个插件让 DS Bot 通过 **ACP 协议** 调度本机 16 个 AI GUI（Trae、Qoder、WorkBuddy、MiniMax Code、豆包、Marvis……）：派活、等结果、收产物、审代码，全部走文件系统，不走
> L42: 1. **ACP Server**（`src/acp/server.js`）— 实现 ACP 协议，把自己注册成 ds-bot 里的「本地 Agent」。负责会话复用、模型上报、权限反向请求、上下文注入。

## 星数曲线

```mermaid
xychart-beta
    title "lnice/agent-gui-team 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4ffa440b718b` · [字段定义](../../DATASET.md)*
