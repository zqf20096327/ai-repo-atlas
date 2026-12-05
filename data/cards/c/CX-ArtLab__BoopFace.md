# CX-ArtLab/BoopFace

⭐ 246 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/CX-ArtLab/BoopFace) · [官网](https://boopface.com) · 组织维护 · 中文 README

**给 AI 机器人与 agent 应用提供表情机器人头像组件**

BoopFace（前身 Agent Robot Avatar）是一个基于 SVG 与原生 JavaScript 的 Web Component 机器人头像组件，零运行时依赖，用于为 AI 助手、agent 与聊天应用提供表情与状态反馈。30+ 表达覆盖思考、等待、成功、失败、语音监听/说话等状态；支持平面或 3D 头部、188 款皮肤、指针跟随与拖拽等交互。通过 connectAgent() 接入 AG-UI、OpenAI、Anthropic、Vercel AI SDK 等事件流自动切换表情，并支持语音对话的听/想/说表达序列。另有 BoopFace Embedded 可在 ESP32、STM32、Raspberry Pi Pico 板载屏幕运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 Web Component + SVG + vanilla JavaScript，零运行时依赖，lite 版约 92 KB
- 30+ 表达，AI 流事件（AG-UI/OpenAI/Anthropic/Vercel AI SDK）直接驱动表情
- 语音对话表达序列（listening/waiting/speaking），音量驱动眼睛动画
- BoopFace Embedded 支持 ESP32/STM32/Raspberry Pi Pico 板载屏幕

## 适用场景

- 给聊天机器人或 agent 界面加上会表达情绪的头像
- 语音助手按听/想/说切换表情反馈
- 在嵌入式开发板的小屏幕上显示机器人表情

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L13: BoopFace is a lightweight, expressive robot avatar component for AI bots, agents and interactive apps. Thinking, wa
> L57: - Events from AI streams drive the expressions directly (AG-UI, OpenAI, Anthropic, Vercel AI SDK), voice conversati

## 星数曲线

```mermaid
xychart-beta
    title "CX-ArtLab/BoopFace 星数(近 22 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 61 --> 262
    line [77, 83, 87, 88, 154, 162, 168, 178, 188, 199, 205, 208, 209, 210, 214, 223, 227, 231, 235, 244, 245, 246]
```

2026-11-08 77 → 2026-12-05 246（+169）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `826da4558996` · [字段定义](../../DATASET.md)*
