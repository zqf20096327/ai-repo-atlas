# AbsoluteMode/whytap

⭐ 71 · Swift · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/AbsoluteMode/whytap) · [官网](https://whytap.ai) · 个人维护

**Mac 刘海区集成语音听写、会议纪要与 AI Agent 的效率应用**

驻留在 macOS 刘海（notch）的效率应用，功能包括：Drop 语音听写（可自纠错）、Agent 问答、命令审批（Case）、会议纪要生成、区域截图（Shot）、剪贴板历史、待办与日历、HDR 亮度扩展、通知卡片与实时数字监控等。AI 部分采用 BYOK 模式：用户自带 API key、API 额度或自托管 OpenAI 兼容服务器，本地语音转写仅支持 Apple Silicon。通过 Homebrew 安装，提供 Claude Code 与 Codex 的 MCP 插件用于配置与管理。要求 macOS 14.2+，无账号、无遥测，Apache-2.0 开源核心。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音听写与会议纪要在刘海区完成，支持输出语言与自定义词表
- BYOK 模式：自带 key/额度或自托管 OpenAI 兼容服务器，本地语音转写（Apple Silicon）
- 提供 Claude Code / Codex 的 MCP 插件，可代为修改设置与切换模型
- 无账号、零遥测，Developer ID 签名公证

## 适用场景

- 在 Mac 上用语音代替付费听写服务
- 会议通话后自动生成待办与下一步事项
- 用 Claude Code 或 Codex 代为管理应用配置
- 用一个免费应用替代多个付费订阅工具

## 场景标签

`语音识别` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  The macOS productivity app, built for your&nbsp;harness.
> L101:  Your own keys (BYOK, billed by the provider); Local speech-to-text (on this Mac, Apple Silicon); Self-hosted (Ope

## 星数曲线

```mermaid
xychart-beta
    title "AbsoluteMode/whytap 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 4 --> 77
    line [10, 13, 14, 15, 16, 20, 29, 49, 55, 56, 62, 71]
```

2026-12-03 10 → 2026-12-23 71（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `30471422b01a` · [字段定义](../../DATASET.md)*
