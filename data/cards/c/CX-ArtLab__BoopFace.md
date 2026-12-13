# CX-ArtLab/BoopFace

⭐ 256 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/CX-ArtLab/BoopFace) · [官网](https://boopface.com) · 组织维护 · 中文 README

**给 AI 机器人/Agent 提供 40+ 表情头像的前端组件**

以原生 Web Component 形式发布的机器人头像组件，用 SVG 与 vanilla JavaScript 实现，零运行时依赖。提供 40+ 表达 Agent 状态的表情、22 种头形、268 种皮肤、2D/3D 视图切换；可通过 connectAgent() 接收 AI SDK 的事件流自动展示思考、工具调用、回复等状态，支持 AG-UI、OpenAI、Anthropic、Vercel AI SDK 格式及语音对话表情；另有可在 ESP32/STM32/Raspberry Pi Pico 板载屏幕运行的 Embedded 版本。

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

- 40+ 表情覆盖 idle/等待/思考/成功/失败等 Agent 状态
- connectAgent() 直接消费 AG-UI/OpenAI/Anthropic/Vercel AI SDK 事件流驱动表情
- 原生 Web Component，零运行时依赖，lite 版约 98 KB
- BoopFace Embedded 支持 ESP32、STM32、Raspberry Pi Pico 板载屏幕

## 适用场景

- 为聊天助手或 coding agent 添加状态表情反馈
- 语音对话助手展示聆听/思考/说话状态
- 桌面伴侣、虚拟宠物、聊天机器人头像
- 在嵌入式设备屏幕上运行同款表情头像

## 场景标签

`聊天机器人` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L13: BoopFace is a lightweight, expressive robot avatar component for AI bots, agents and interactive apps. Every state 
> L56: - Events from AI streams drive the expressions directly (AG-UI, OpenAI, Anthropic, Vercel AI SDK), voice conversati

## 星数曲线

```mermaid
xychart-beta
    title "CX-ArtLab/BoopFace 星数(近 22 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 153 --> 265
    line [162, 168, 178, 188, 199, 205, 208, 209, 210, 214, 223, 227, 231, 235, 244, 245, 246, 248, 250, 252, 256, 256]
```

2026-11-14 162 → 2026-12-13 256（+94）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `25e17093d8bb` · [字段定义](../../DATASET.md)*
