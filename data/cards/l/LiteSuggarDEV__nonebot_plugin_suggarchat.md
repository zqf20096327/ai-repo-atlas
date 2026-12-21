# LiteSuggarDEV/nonebot_plugin_suggarchat

⭐ 44 · Python · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/LiteSuggarDEV/nonebot_plugin_suggarchat) · 个人维护 · 中文 README

**NoneBot2 聊天智能体插件：为 QQ 机器人接入 LLM 对话**

基于 AmritaCore 的 NoneBot2 插件，将 OneBot V11 协议端（NapCat/Lagrange/go-cqhttp）接入 LLM，提供群聊与私聊双模式的聊天机器人。支持 AT 触发、上下文管理、会话超时清理、多模型与多角色（预设）热切换、提示词防泄露、异常日志推送管理群等。配置文件（JSON 模型预设与 TOML 提示词模板）保存后自动热重载，无需重启。定位为轻量完整聊天智能体，README 指出复杂 Agent 编排需迁移至 AmritaBot。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 OpenAI / DeepSeek / Gemini 等多种模型协议
- 多模型与多角色（预设）热切换，配置热重载
- 群聊/私聊双模式，AT 触发与智能上下文管理
- 模块化模型预设与提示词模板架构，插件 API 开放

## 适用场景

- 给自己的 QQ 群/私聊机器人接入 LLM 日常聊天能力
- 在多个模型预设间热切换而不重启机器人
- 用自定义提示词模板塑造机器人的不同角色

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5:  基于 AmritaCore 的轻量完整聊天智能体插件
> L25: > 本插件定位为**轻量完整的聊天智能体**，面向日常聊天场景；
> L30: - ✅ 开箱即用的多种模型协议支持（OpenAI / DeepSeek / Gemini 等）

## 星数曲线

```mermaid
xychart-beta
    title "LiteSuggarDEV/nonebot_plugin_suggarchat 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-21"]
    y-axis "stars" 42 --> 45
    line [43, 44, 44]
```

2026-11-22 43 → 2026-12-21 44（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fa320f321bf4` · [字段定义](../../DATASET.md)*
