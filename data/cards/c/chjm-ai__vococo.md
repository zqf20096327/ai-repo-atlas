# chjm-ai/vococo

⭐ 42 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/chjm-ai/vococo) · 个人维护 · 中文 README

**基于 Claude 订阅的个人常驻语音 AI 助理**

单用户、常驻、语音优先的个人 AI 助理框架，基于 claude-agent-sdk 构建：TUI/CLI/Web 多渠道共享同一主会话，支持按住说话 STT、TTS 朗读与 Omni 实时通话；提供定时任务调度、Agent 分层委托（最多两层五任务）、Markdown 长期记忆、三档危险操作安全闸与手机审批。依赖 Claude Pro/Max 订阅或 Anthropic 兼容端点，可热切换 DeepSeek/Kimi 等供应商。常驻脚本仅覆盖 macOS，Linux 需自行编写 systemd unit。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音优先：STT、TTS 与可打断的 Omni 实时通话
- TUI/CLI/Web 多渠道共用一个会话，Web 支持 PWA 手机直达
- Agent 分层委托与 Git worktree 会话隔离
- 定时任务支持 cron/interval/once 与固定脚本模式

## 适用场景

- 用语音通话给个人助理派活并管理任务
- 定时让助理主动推送分析或执行脚本
- 通过飞书 CLI 处理文档与消息

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5:  基于 Claude 订阅 的个人 AI 助理，单用户、常驻、语音优先、多渠道共用一个大脑。
> L25: - **语音优先** — 按住说话（STT）、TTS 朗读、Omni 实时免提通话（可打断）
> L150: core/                  agent 循环(claude-agent-sdk)· client 保温池 · prompt 组装

## 星数曲线

```mermaid
xychart-beta
    title "chjm-ai/vococo 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-11-12 42 → 2026-12-11 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `6c0f020afcd8` · [字段定义](../../DATASET.md)*
