# CorvinLabs/CorvinOS

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/CorvinLabs/CorvinOS) · [官网](https://corvin-labs.com) · 组织维护

**为 Claude Code 提供记忆、门控与合规的自托管代理运行环境**

自托管平台，定位为 Claude Code 的'放大器'：跨会话记录每轮对话形成会话账本，在引擎启动前运行规则与数据流检查（经 Claude Code 自身 hook 机制接入），将检查发现写入知识库与哈希链审计轨迹供下轮使用。按 EU AI Act 与 GDPR 合规设计。通过 git clone + install.sh 安装（无 PyPI 包），安装器自带 uv、Node.js 与 Claude Code；提供浏览器控制台（127.0.0.1:8765）、VS Code/PyCharm 插件，支持 systemd/LaunchAgent/计划任务自启动，并可经 Discord、Telegram、WhatsApp、Slack 与 Email 连接（标题描述）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨会话记忆：每轮逐字记录于工作目录外的会话账本
- 路径门经 Claude Code hook 机制在引擎启动前做检查
- 哈希链审计轨迹与合规基线（EU AI Act / GDPR by design）
- 可经 Claude Code 插件市场以 /corvin:install 安装与更新

## 适用场景

- 让 Claude Code 在多个会话间保留记忆与检查结论
- 需要按 EU AI Act 与 GDPR 架构化合规的团队 AI 工作流
- 通过本地控制台与 IDE 插件统一管理 AI 代理工作
- 将代理接入 Discord/Telegram/Slack 等消息渠道

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3:  CorvinOS is an amplifier for Claude Code.
> L54: - **Rules before every engine.** House rules and a data-flow gate check before an engine starts; the path gate hook
> L13:  GDPR and EU AI Act by design

## 星数曲线

```mermaid
xychart-beta
    title "CorvinLabs/CorvinOS 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-19", "2026-12-24"]
    y-axis "stars" 24 --> 28
    line [25, 26, 27, 27]
```

2026-11-25 25 → 2026-12-24 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `87ad1dcad6c9` · [字段定义](../../DATASET.md)*
