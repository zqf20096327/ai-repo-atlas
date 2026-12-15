# CX-ArtLab/BoopFace

⭐ 257 · JavaScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/CX-ArtLab/BoopFace) · [官网](https://boopface.com) · 组织维护 · 中文 README

**给 AI 机器人/智能体提供可表达情绪的机器人头像组件**

BoopFace 是一个基于原生 Web Component 与 SVG 的零依赖 JavaScript 头像组件，为聊天助手、编码 agent、桌面伴侣等提供表情与状态反馈：内置 40+ 表达式、22 种头型、268 套皮肤，支持 2D/3D 头部切换与指针跟随、拖拽等交互。通过 connectAgent() 可将 AG-UI、OpenAI、Anthropic、Vercel AI SDK 的事件流映射为表情；另含语音对话表情集与可在 ESP32/STM32/Pico 屏幕上运行的 Embedded 版本。lite 构建约 66 KB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 Web Component + SVG，零运行时依赖，lite 构建约 66 KB
- connectAgent() 将 AG-UI/OpenAI/Anthropic/Vercel AI SDK 流事件映射为表情
- 40+ 表达式、22 种头型、268 套纯 SVG 皮肤，支持 2D/3D 切换
- BoopFace Embedded 可在 ESP32/STM32/Raspberry Pi Pico 板载屏幕运行

## 适用场景

- 给聊天机器人或 agent 前端加一个会表达状态的头像
- 语音助手按听说流程切换倾听/思考/说话表情
- 在嵌入式设备屏幕上显示同一套机器人表情

## 场景标签

 · 领域:前端组件/机器人 UI

## 证据(README 行号)

> L13: BoopFace is a lightweight, expressive robot avatar component for AI bots, agents and interactive apps. Every state 
> L56: - Events from AI streams drive the expressions directly (AG-UI, OpenAI, Anthropic, Vercel AI SDK), voice conversati

## 星数曲线

```mermaid
xychart-beta
    title "CX-ArtLab/BoopFace 星数(近 21 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15"]
    y-axis "stars" 171 --> 264
    line [178, 188, 199, 205, 208, 209, 210, 214, 223, 227, 231, 235, 244, 245, 246, 248, 250, 252, 256, 257, 257]
```

2026-11-16 178 → 2026-12-15 257（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `088743eea229` · [字段定义](../../DATASET.md)*
