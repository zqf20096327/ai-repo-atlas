# Pal-AI-Lab/Cortico

⭐ 397 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Pal-AI-Lab/Cortico) · [官网](https://palailab.org) · 组织维护 · 中文 README

**事件流 Agent 框架：构建人格化持续运行的 AI bot**

Cortico 是一个以事件流为核心设计的 agent 框架（agent harness），面向自主、持续运行并接收混合实时输入的 agent，用于构建人格 bot、AI 主播、角色扮演等应用。架构分 Core/Persona/Memory/World 四层，通过扩展系统（Cortico World）以事件传递和工具调用对接外部环境，单个 bot 可同时观察和操作聊天平台、直播、游戏等多种环境。内置 WebUI 管理端点、World 与系统提示词，需 Node 22+，以 pnpm 从源码运行。另提供 Cortina 系统，由 AI agent 辅助非开发者以对话方式构建扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以事件流设计的原生 agent 框架，四层架构（Core/Persona/Memory/World）
- 扩展系统 Cortico World：事件传递与工具调用作为输入输出
- 内置 QQ、Bilibili 直播、Minecraft、Web Search 等 World，扩展发布于 npm
- WebUI 支持配置模型端点、凭据与运行参数，支持 11 种语言

## 适用场景

- 搭建驱动 Live2D 模型、TTS 语音与 OBS 叠加层的 AI VTuber
- 在 QQ 群、B 站直播等平台运行人格化对话 bot
- 让 bot 通过 Mineflayer 观察游戏状态并自主执行操作
- 通过 Cortina 以对话方式让 AI 帮助构建自定义扩展

## 场景标签

`Agent 框架` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L22: Cortico is an agent harness designed around an event stream, built for autonomous, continuously running agents with
> L29: 2. 🤖 A native agent harness: everything is designed around the agent.
> L30: 3. 🔌 Modular LLM provider components: built on the Responses protocol inside, supporting various upstream LLM APIs 

## 星数曲线

```mermaid
xychart-beta
    title "Pal-AI-Lab/Cortico 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 383 --> 398
    line [384, 385, 386, 388, 390, 392, 393, 395, 394, 395, 396, 397, 395, 397]
```

2026-11-27 384 → 2026-12-26 397（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0f9dff5674c9` · [字段定义](../../DATASET.md)*
