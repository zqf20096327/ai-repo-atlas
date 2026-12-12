# zeikar/charivo

⭐ 31 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/zeikar/charivo) · [官网](https://charivo.vercel.app) · 个人维护

**给开发者构建可对话 Live2D AI 角色的模块化 TypeScript 框架**

Charivo 将 Live2D 角色拆分为 body（core 的 perform/react/interrupt 与发言权仲裁）、brain（文本聊天或实时语音管理器）和模态包（LLM/TTS/STT/realtime/render），各部分可独立替换。浏览器直连客户端仅限开发调试（密钥会暴露），生产路径经由 @charivo/server/* 的服务端路由中转。README 明确说明它不负责规划、持久记忆与发言决策，这些归应用或外部 agent 运行时。以 npm 包与示例工程（web、vtuber）分发。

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

- core/brain/模态包分层，各环节可替换而无需重写整栈
- LLM 通过工具调用 setExpression/playMotion/lookAt 驱动表情与动作，含唇形同步
- 实时语音支持 OpenAI Realtime 与 Gemini Live 两种提供方，切换仅改客户端与 startSession 调用
- 无需 LLM 与 API key 的浏览器 Playground demo

## 适用场景

- 在网页应用中嵌入能与用户语音对话的 Live2D 角色
- 让 LLM 回复同时驱动角色的表情、动作与视线
- 搭建自主播报的虚拟主播节目（examples/vtuber）

## 场景标签

`语音 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: Charivo is a modular TypeScript framework for voice, expression, motion, gaze,
> L165: - LLM: `@charivo/llm/remote` + a server route using a provider package such as `@charivo/server/openai`, `@charivo
> L226: Charivo is the character's embodiment, not an agent framework. Planning,

## 星数曲线

```mermaid
xychart-beta
    title "zeikar/charivo 星数(近 5 点)"
    x-axis ["2026-11-13", "2026-11-16", "2026-12-06", "2026-12-09", "2026-12-12"]
    y-axis "stars" 27 --> 32
    line [28, 29, 30, 31, 31]
```

2026-11-13 28 → 2026-12-12 31（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `791d1a67e57a` · [字段定义](../../DATASET.md)*
