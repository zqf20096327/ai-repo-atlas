# Wode44398/muse-bridge

⭐ 37 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Wode44398/muse-bridge) · 个人维护 · 中文 README

**在 Muse VM 上一条消息部署 Claude Code 及多模型 agent 工作台**

面向 Muse agent VM 用户的部署工具：向 Muse 发送一条消息即可完成 Claude Code 的下载、校验、安装、watchdog 注册与首次使用引导，全程无需终端。安装后通过浏览器（手机/电脑）访问工作区，基于官方 Claude Agent SDK 提供工具调用、子代理、会话恢复等能力；可选安装 dimensio 多模型工作台，模型密钥经 Model Hub 统一配置。需要 Muse 账户，Claude Code 需自备 Pro/Max 订阅 token，dimensio 需至少一家模型商的 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一条消息驱动 Muse 完成部署、watchdog 自愈与版本更新/回滚
- 基于官方 Claude Agent SDK：子代理、上下文压缩、会话恢复、PR 跟踪
- Model Hub 统一接入 Anthropic/OpenAI/Gemini 兼容端点与多家国产模型 API
- 提供 Android App 与 Windows 桌面客户端连接，界面支持英文/简体中文

## 适用场景

- 在 Muse VM 上免终端部署浏览器可用的 Claude Code
- 手机上通过浏览器或 App 使用 Claude Code 写代码、操作文件
- 用一套密钥配置在多个模型（DeepSeek/Kimi/GLM/Qwen 等）间切换
- 多用户场景下用邀请码给朋友分发各自的 agent 配额

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5: **One-message deployment of Claude Code on your Muse agent VM.** Once it's installed, open a URL in any browser, on 
> L16: - **Full Claude Code.** Powered by the official Claude Agent SDK: tool use, subagents, workflows, context compactio
> L20: - **dimensio, a multi-model workspace.** Its models come from the Model Hub and you can switch at any time. It has 

## 星数曲线

```mermaid
xychart-beta
    title "Wode44398/muse-bridge 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-29"]
    y-axis "stars" 32 --> 38
    line [33, 34, 35, 36, 37, 37]
```

2026-11-30 33 → 2026-12-29 37（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `e849a44bb2db` · [字段定义](../../DATASET.md)*
