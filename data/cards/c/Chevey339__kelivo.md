# Chevey339/kelivo

⭐ 5,161 · Dart · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/Chevey339/kelivo) · [官网](https://kelivo.psycheas.top) · 组织维护 · 中文 README

**移动与桌面端多模型 LLM 聊天客户端**

基于 Flutter 的跨平台 LLM 客户端，覆盖 Android/iOS/macOS/Windows/Linux（另有 HarmonyOS 独立仓库）。用户接入自己的 API key 或账号登录，在 OpenAI、Gemini、Claude、DeepSeek、OpenRouter 及任意 OpenAI 兼容端点之间切换。除聊天外支持联网搜索、MCP 服务器、技能导入与长期记忆；绑定 workspace 后模型可通过八个工具读写文件、运行命令，手机端经 PRoot/iSH 运行 Linux 沙箱，桌面端使用系统 shell。对话与设置本地存储，可备份到 WebDAV 或 S3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五平台+HarmonyOS 的跨平台客户端，数据本地存储
- workspace 八工具（shell/读写文件/grep 等）+ 手机端 Linux 沙箱
- MCP 服务器（Streamable HTTP/SSE/STDIO）与 SKILL.md 技能导入
- 后台管线的长期记忆（身份/工作流/语气/指令四类）

## 适用场景

- 在手机上用一个应用切换多家模型服务商
- 让模型在本地沙箱里读写文件、跑命令完成任务
- 给不同助手配置模型、提示词、记忆与工具组合

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **An open-source LLM client for mobile and desktop.**
> L26: Kelivo is a cross-platform LLM client built with Flutter for Android, iOS, macOS, Windows and Linux. Connect your o
> L113: - **Native protocols**: OpenAI Chat Completions and Responses API, Google Gemini and Vertex AI, and Anthropic Clau

## 星数曲线

```mermaid
xychart-beta
    title "Chevey339/kelivo 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 4706 --> 5202
    line [4747, 4780, 4797, 4809, 4821, 4832, 4847, 4864, 4874, 4888, 4902, 4910, 4930, 4956, 4968, 4979, 4992, 5002, 5017, 5026, 5044, 5060, 5076, 5108, 5134, 5146, 5161]
```

2026-11-25 4,747 → 2026-12-24 5,161（+414）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `d5596b906d23` · [字段定义](../../DATASET.md)*
