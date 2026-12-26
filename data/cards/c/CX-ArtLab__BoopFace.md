# CX-ArtLab/BoopFace

⭐ 280 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/CX-ArtLab/BoopFace) · [官网](https://boopface.com) · 个人维护 · 中文 README

**为 AI 机器人/Agent 提供表情化的机器人头像 Web 组件**

BoopFace 是一个基于 SVG 与原生 JavaScript 的 Web Component 机器人头像组件，零运行时依赖，MIT 许可。为聊天助手、编码 Agent、桌面伴侣、虚拟宠物等提供表情与状态反馈：40+ 表达、22 种头形、268 种皮肤，支持平面与 3D 头部，眼睛跟随指针并响应拖拽、挤压、抚摸等交互。提供 connectAgent() 接收 AI SDK 流事件自动切换表情，支持 AG-UI、OpenAI、Anthropic、Vercel AI SDK 格式，含语音对话表达组；BoopFace Embedded 可在 ESP32 等板载屏幕运行。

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

- 40+ 表达覆盖等待、思考、成功、失败等 Agent 状态
- connectAgent() 直接消费 AI 流事件（AG-UI/OpenAI/Anthropic/Vercel AI SDK）
- 原生 Web Component，SVG 渲染，零运行时依赖，lite 构建约 66 KB
- BoopFace Embedded 在 ESP32/STM32/Raspberry Pi Pico 板载屏幕运行同套表达

## 适用场景

- 给我的聊天机器人加一个可交互的表情头像
- Agent 等待/工具调用/出错时用表情做状态反馈
- 语音助手界面中展示听/想/说各阶段
- 在 ESP32 屏幕上给嵌入式设备加表情脸

## 场景标签

 · 领域:前端 UI 组件/机器人交互

## 证据(README 行号)

> L13: BoopFace is a lightweight, expressive robot avatar component for AI bots, agents and interactive apps. Every state 
> L56: - Events from AI streams drive the expressions directly (AG-UI, OpenAI, Anthropic, Vercel AI SDK), voice conversati
> L58: - BoopFace Embedded: the same expressions run on board screens (ESP32, STM32, Raspberry Pi Pico)

## 星数曲线

```mermaid
xychart-beta
    title "CX-ArtLab/BoopFace 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 218 --> 285
    line [223, 227, 231, 235, 244, 245, 246, 248, 250, 252, 256, 257, 259, 260, 264, 266, 270, 272, 275, 278, 279, 280]
```

2026-11-27 223 → 2026-12-26 280（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8d61eaf3adfb` · [字段定义](../../DATASET.md)*
