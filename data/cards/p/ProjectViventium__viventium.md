# ProjectViventium/viventium

⭐ 11 · Python · NOASSERTION · 推送 2026-11-21 · [GitHub](https://github.com/ProjectViventium/viventium) · [官网](https://www.viventium.ai) · 组织维护

**macOS 本地优先的个人 AI 外脑：语音+聊天+后台 agent+记忆**

面向个人用户的本地优先 AI 系统安装器与运行栈：通过源码检出脚本在 macOS 上完成原生运行时安装，提供主 agent 与内置后台 agent、语音通话、记忆与回忆、晨报与日程、加密浏览器录入的 API key 管理及 BYOK 供应商配置。默认通过 Codex 使用 xPerfect Main；提供 bin/viventium 系列命令做启动、停止、升级与诊断。当前支持目标为 macOS 本地安装与 Apple Silicon，Intel 支持尚未声明完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语音+聊天共享同一上下文的连续层
- 可引导的后台 agent：先快速回复，深度工作继续执行
- 可累积的记忆：活动上下文、偏好、草稿与跟进
- 加密浏览器录入的 OpenAI/Anthropic API key 与可选 BYOK（Groq、xAI、Google、OpenRouter 等）

## 适用场景

- 在 Mac 本地搭建属于自己的语音/聊天个人 AI 助手
- 让后台 agent 在不阻塞对话的情况下完成耗时任务
- 用自带 API key 接入多家模型供应商并保留本地记忆

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L35: - **Voice + chat, one continuity layer**: think out loud, type when needed, and keep the same context across both.
> L49: - the main `Viventium` agent plus built-in background agents
> L52: - encrypted browser-entered API keys for OpenAI and Anthropic

## 星数曲线

```mermaid
xychart-beta
    title "ProjectViventium/viventium 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-09 11 → 2026-12-11 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `b6363bebb390` · [字段定义](../../DATASET.md)*
