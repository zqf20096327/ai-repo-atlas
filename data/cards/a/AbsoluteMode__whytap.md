# AbsoluteMode/whytap

⭐ 49 · Swift · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/AbsoluteMode/whytap) · [官网](https://whytap.ai) · 个人维护

**Mac 刘海区一站式工具：听写/会议纪要/Agent/截图等合于一体**

运行在 Mac 刘海区的生产力应用，功能包括语音听写（Drop Smart/Drop Fast）、会议纪要、Notch 内 AI Agent 回答、命令审批（Case）、区域截图、HDR 亮度提升、待办与日历、通知卡片与实时数字监控。AI 部分采用 BYOK 模式，用户自带 API key，支持本地语音转写（Apple Silicon）与 OpenAI 兼容自托管服务器；提供 MCP 插件让 Claude Code 或 Codex 读写其配置。通过 Homebrew 安装，要求 macOS 14.2+，支持 Apple Silicon 与 Intel，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音听写支持口误修正与自定义输出语言/词表
- MCP 插件接入 Claude Code/Codex，可由 Agent 修改设置
- BYOK 模式：使用自有 key、本地转写或自托管服务器
- 集成待办/日历、通知监控、历史检索等系统工具

## 适用场景

- 用语音在任意输入框口述文字并即时修正
- 将通话转成会议纪要与待办任务
- 在刘海区直接向 AI 提问并审批命令
- 让 Claude Code 帮忙配置模型与提供商

## 场景标签

`语音识别` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9:  macOS 14.2+ &nbsp;·&nbsp; Apple Silicon &amp; Intel &nbsp;·&nbsp; Developer ID Signed &amp; Notarized &nbsp;·&nbsp;
> L99:  Your own keys (BYOK, billed by the provider); Local speech-to-text (on this Mac, Apple Silicon); Self-hosted (Open
> L71:  Ask Claude Code or Codex to work with Whytap for you.

## 星数曲线

```mermaid
xychart-beta
    title "AbsoluteMode/whytap 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 7 --> 52
    line [10, 13, 14, 15, 16, 20, 29, 49]
```

2026-12-03 10 → 2026-12-18 49（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `c5d8dda37930` · [字段定义](../../DATASET.md)*
