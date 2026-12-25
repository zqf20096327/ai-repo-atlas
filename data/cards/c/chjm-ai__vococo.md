# chjm-ai/vococo

⭐ 42 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/chjm-ai/vococo) · 个人维护 · 中文 README

**基于 Claude 订阅的单用户语音优先个人 AI 助理**

Python 编写的个人 AI 助理：以 Claude Pro/Max 订阅（或 Anthropic 兼容端点）为大脑，提供 TUI/CLI/Web 三端共用的统一会话，支持按住说话 STT、TTS 与 Omni 实时通话；内置定时任务（cron/interval/once）、Agent 分层委托（最多两层五个子任务）、Markdown 长期记忆（~/AI_BRAIN）、多供应商热切换与危险操作三档审批闸。常驻部署文档面向 macOS+zsh，Linux 需自行写 systemd unit。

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

- 语音优先：STT 按住说话、TTS 朗读、Omni 实时可打断通话
- 定时任务支持脚本模式，特定信号输出可零 LLM 调用
- Agent 分层委托：两层/五任务自动链与回执投递
- 危险操作三档安全闸与手机审批

## 适用场景

- 语音通话给助理派活并管理日常任务
- 设置每天定时推送的自动化 Agent 任务
- 在手机浏览器通过 PWA 与同一会话交互
- 接入 DeepSeek/Kimi 等 Anthropic 兼容端点切换模型

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5:  基于 Claude 订阅 的个人 AI 助理，单用户、常驻、语音优先、多渠道共用一个大脑。
> L25: - **语音优先** — 按住说话（STT）、TTS 朗读、Omni 实时免提通话（可打断）
> L294: **前置**:Python ≥ 3.11、uv、一份 Claude Pro/Max 订阅

## 星数曲线

```mermaid
xychart-beta
    title "chjm-ai/vococo 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-11-26 42 → 2026-12-25 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `10ba3db0ed47` · [字段定义](../../DATASET.md)*
