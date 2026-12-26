# zeikar/charivo

⭐ 35 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/zeikar/charivo) · [官网](https://charivo.vercel.app) · 个人维护

**TypeScript 框架：为 AI VTuber/伴侣构建 Live2D 形象与语音**

模块化的 TypeScript 框架，覆盖语音、表情、动作、视线与实时对话，将编排、有状态管理器、浏览器端客户端与服务端提供者分层解耦，可逐个替换。角色可用 Live2D 或开源替代方案 Iki 渲染；LLM 对话中模型可调用 setExpression/playMotion/lookAt 等 avatar 工具驱动表情动作；支持 TTS、STT、唇形同步与 speech-to-speech 实时语音。README 明确其定位是角色的身体而非 agent 框架：规划、持久记忆与说话时机由上层应用决定。提供 Playground、Web demo、Companion demo 三个浏览器示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模块化包结构：core/llm/tts/stt/realtime/render 按层拆分，可替换
- LLM 通过 catalog 约束的工具调用驱动表情与动作，另有分类器调用方案
- 实时语音支持 Gemini Live 与 OpenAI Realtime 两种后端，客户端可切换
- 区分浏览器直连（仅开发用）与服务端中转（生产路径）两种接入方式

## 适用场景

- 开发带 Live2D 形象的网页 AI 聊天伴侣
- 搭建自动说话排程的 AI VTuber 节目
- 为已有应用添加会说话、有表情的虚拟角色

## 场景标签

`语音 Agent` `语音合成` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L23: Charivo is a modular TypeScript framework for voice, expression, motion, gaze,
> L226: Charivo is the character's embodiment, not an agent framework. Planning,

## 星数曲线

```mermaid
xychart-beta
    title "zeikar/charivo 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 28 --> 36
    line [29, 30, 31, 32, 34, 35, 35]
```

2026-11-27 29 → 2026-12-26 35（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `98a1dbf46cc6` · [字段定义](../../DATASET.md)*
