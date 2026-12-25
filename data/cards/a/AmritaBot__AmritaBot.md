# AmritaBot/AmritaBot

⭐ 24 · Python · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/AmritaBot/AmritaBot) · [官网](https://bot.amritabot.com/) · 组织维护 · 中文 README

**基于 NoneBot2 的 LLM Agent 聊天机器人框架**

基于 NoneBot2 与 AmritaCore 构建的聊天机器人项目，提供 Agent 推理、多模态内容处理、会话与历史管理、MCP Client 集成，原生支持 Onebot-V11 协议对接 QQ 等平台，并可选用 Milky 与 Telegram 适配器。内置 FastAPI + React 构建的 WebUI 管理界面与 CLI 工具，配置通过 .env 注入。开发需 Python 3.10+、uv 与 Bun 1.x，采用 AGPL-3.0 许可证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生支持 Anthropic/OpenAI/DeepSeek/Gemini 等多种供应商
- 内置 Agent 推理与 MCP Client 集成
- 支持 Onebot-V11 协议对接 QQ，可选 Milky/Telegram 适配器
- 集成 WebUI 与一体化 CLI 管理工具

## 适用场景

- 在 QQ 群中部署 LLM 聊天机器人
- 搭建支持多供应商模型的 Agent 助手
- 通过 WebUI 可视化管理机器人配置

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: - **供应商无关性**: 基于AmritaCore原生开发，原生支持Anthropic/OpenAI/DeepSeek/Gemini等多种厂商。
> L15: - **插件化架构**: 模块化设计，易于扩展和定制，复用NoneBot2插件系统
> L18: - **Agent**: 支持Agent推理

## 星数曲线

```mermaid
xychart-beta
    title "AmritaBot/AmritaBot 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-26 24 → 2026-12-25 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `875dcd3c2b28` · [字段定义](../../DATASET.md)*
