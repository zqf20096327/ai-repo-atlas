# chjm-ai/vococo

⭐ 42 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/chjm-ai/vococo) · 个人维护 · 中文 README

**基于 Claude 订阅的单用户常驻语音 AI 私人助理**

以 Claude 订阅令牌为默认后端的个人助理：语音优先（按住说话 STT、TTS、Omni 实时可打断通话），TUI/CLI/Web 三端共享同一会话，支持定时任务推送、Agent 分层委托、Markdown 长期记忆库与多供应商热切换。内置三档危险操作审批闸与手机审批、doctor 自检和看门狗。需要 Python ≥3.11、uv 与 Claude Pro/Max 订阅或 Anthropic 兼容端点；macOS/Linux 已验证，Windows 未测；订阅令牌仅限个人自用，商用需改回 API key 计费。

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

- 语音优先交互：STT 按住说话、TTS 朗读、Omni 实时可打断通话
- TUI/CLI/Web 三端共用一个主会话与记忆（~/AI_BRAIN，纯 Markdown）
- 多供应商热切换：DeepSeek/Kimi/Anthropic 兼容中转，Web 设置页添加即生效
- 三档安全闸 + 手机审批 + doctor 自检 + 看门狗防假死

## 适用场景

- 语音通话给助理派活并管理日常任务
- 定时任务（cron/interval/once）主动推送结果
- 多渠道接入一个常驻私人助理大脑
- 个人订阅账号搭建自用 AI 助理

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
    x-axis ["2026-11-02", "2026-12-05"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-11-02 42 → 2026-12-05 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `e337c5d3882e` · [字段定义](../../DATASET.md)*
