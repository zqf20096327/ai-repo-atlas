# AbsoluteMode/whytap

⭐ 92 · Swift · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/AbsoluteMode/whytap) · [官网](https://whytap.ai) · 个人维护

**Mac 刘海区免费效率应用：听写、会议纪要、Agent、截图等合一**

运行在 macOS 刘海区的效率工具，集成多个付费应用的常用功能：语音听写（可本地语音转文字）、会议纪要、Agent 问答与命令审批、区域截图、历史记录、通知监控、待办日历、HDR 亮度调节等。AI 调用采用 BYOK 模式，支持自有 API key、Apple Silicon 本地语音转文字及 OpenAI 兼容自托管服务器，本身不收费。通过 Homebrew 安装，支持 macOS 14.2+ 与 Intel/Apple Silicon，无账号无遥测，Apache-2.0。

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

- 语音听写、会议纪要、Agent、截图、HDR 亮度等 13 项工具集成于刘海区
- BYOK 模式：自有 API key、本地语音转文字（Apple Silicon）或自托管服务器
- 以 MCP 方式接入 Claude Code 与 Codex，可由其代为配置模型与提供商
- Developer ID 签名公证，无账号、零遥测，Apache-2.0

## 适用场景

- 用一个免费应用替代多个付费订阅工具
- 会议后自动整理纪要并转为待办事项
- 通过 Claude Code 或 Codex 用自然语言管理听写模型与提供商配置

## 场景标签

`语音识别` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L110:  Your own keys (BYOK, billed by the provider); Local speech-to-text (on this Mac, Apple Silicon); Self-hosted (Ope
> L89: claude mcp add --scope user whytap -- /Applications/Whytap.app/Contents/Helpers/whytap mcp
> L125: Starting with 2.3.1, Whytap distributes its open-source core under the

## 星数曲线

```mermaid
xychart-beta
    title "AbsoluteMode/whytap 星数(近 20 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 100
    line [10, 13, 14, 15, 16, 20, 29, 49, 55, 56, 62, 71, 75, 80, 83, 84, 85, 91, 92, 92]
```

2026-12-03 10 → 2027-01-02 92（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `fc8b8e62eb97` · [字段定义](../../DATASET.md)*
