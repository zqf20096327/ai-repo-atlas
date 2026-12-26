# suitedaces/dorabot

⭐ 252 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/suitedaces/dorabot) · [官网](https://dora.so) · 组织维护

**macOS 用户的 24/7 常驻 AI agent 桌面应用**

基于 Electron 的 macOS 桌面应用，内置 IDE 式工作区（Monaco 编辑器、文件管理、Git 面板、PTY 终端），核心是常驻运行的自主 agent：管理目标与任务、维护研究知识库、执行 cron 定时任务、跨会话持久记忆（SOUL/USER/MEMORY.md）、通过 Telegram/Slack 多通道收发消息。复用用户已有的 Claude Code 或 OpenAI Codex 订阅，也接受任意 API key，本地运行不上传数据。仅提供 macOS 安装包，也支持源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 IDE 工作区：Monaco 编辑器、Git 面板、PTY 终端、diff 视图
- 持久记忆与个性化配置（SOUL.md/USER.md/MEMORY.md）
- cron 定时任务与 Apple Calendar 同步，agent 主动通过 Telegram 消息通知
- 40+ 动作的浏览器自动化，复用真实 Chrome 登录态

## 适用场景

- 让 agent 7×24 常驻执行定时任务并主动通知我
- 在 Telegram 上与桌面同记忆的 agent 对话
- 用真实 Chrome 配置做登录态下的网页自动化操作
- 让 agent 自主管理研究课题和目标清单

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  **A 24/7 self-learning AI agent with an integrated IDE workspace that runs itself.**
> L16: The agent manages its own goals, tracks research, messages you on Telegram, runs scheduled tasks, and remembers eve
> L119: If you have a Claude Code or OpenAI Codex subscription, you're good to go. Otherwise, any API key works (Claude, O

## 星数曲线

```mermaid
xychart-beta
    title "suitedaces/dorabot 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-07", "2026-12-10", "2026-12-25", "2026-12-26"]
    y-axis "stars" 249 --> 253
    line [250, 251, 252, 251, 252, 252]
```

2026-11-27 250 → 2026-12-26 252（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0b0187da9a49` · [字段定义](../../DATASET.md)*
