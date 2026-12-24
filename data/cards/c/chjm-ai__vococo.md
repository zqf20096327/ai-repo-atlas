# chjm-ai/vococo

⭐ 42 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/chjm-ai/vococo) · 个人维护 · 中文 README

**基于 Claude 订阅的单用户常驻语音 AI 助理**

个人 AI 助理项目：以 Claude Pro/Max 订阅（或 Anthropic 兼容端点）为模型后端，单用户常驻运行，提供 TUI/CLI/Web 多渠道共用同一主会话。语音优先：STT 按住说话、TTS 朗读、Omni 实时可打断通话。内置任务管理、定时任务（cron/interval/once）、Agent 分层委托、Markdown 长期记忆、多供应商热切换与三档危险操作审批闸。macOS/Linux 部署脚本仅覆盖 macOS 常驻，Windows 未测。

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

- 多渠道（TUI/CLI/Web PWA）共享同一主会话与上下文
- 语音优先：STT、TTS 与 Omni 实时免提通话（可打断）
- Agent 分层委托：最多两层、同链五任务的自动派单与回执
- 定时任务推送与 `vococo doctor` 自检、看门狗防假死

## 适用场景

- 用语音通话给常驻 AI 助理派活并跟进任务
- 设置每天定时推送的分析/提醒任务
- 在 Web 界面管理模型、限额与运行花费面板

## 场景标签

`AI 助手` `语音 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  基于 Claude 订阅 的个人 AI 助理，单用户、常驻、语音优先、多渠道共用一个大脑。
> L23: - **多渠道，一个会话** — TUI / CLI / Web（自建 PWA，手机浏览器直达）；全端共享同一主会话
> L282: **前置**:Python ≥ 3.11、uv、一份 Claude Pro/Max 订阅

## 星数曲线

```mermaid
xychart-beta
    title "chjm-ai/vococo 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-11-25 42 → 2026-12-24 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8eda013a6c90` · [字段定义](../../DATASET.md)*
