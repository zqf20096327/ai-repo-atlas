# UmarSiddiqui/heymate

⭐ 13 · Swift · MIT · 推送 2026-12-24 · [GitHub](https://github.com/UmarSiddiqui/heymate) · [官网](https://sayheymate.com) · 个人维护

**macOS 开源 AI 桌面助手：语音问屏、听写、委派 AI 代理任务**

面向 macOS 用户的本地优先 AI 助手：读取屏幕上下文回答问题并语音播报，在桌面叠加绘制图表/3D 图形，向任意 Mac 应用听写输入，并可创建带个性与工作区的"mate"代理执行任务与例行工作，操作发送/删除/支付前需确认。通过 Brain 设置接入 ChatGPT (Codex)、Claude 或自定义 API，支持 Anthropic/OpenAI 两种格式及本地兼容服务器；语音的 Parakeet 识别与 Phonon 合成本地运行于 Apple silicon。需要 macOS 14.2+，屏幕引导需视觉模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音问屏：屏幕上下文 + 语音引导 + 桌面叠加图形回答
- 创建 mate 代理执行任务，习惯存于 AGENTS.md，支持 Composio/MCP/Chrome 扩展连接
- Parakeet 听写与 Phonon 语音本地运行于 Apple silicon
- 支持 Anthropic/OpenAI 两种 API 格式与本地兼容服务器

## 适用场景

- 让 AI 逐步引导我完成当前屏幕上的软件操作
- 创建研究员/编辑/日程助手等代理并交给它们例行任务
- 在任意 Mac 应用里用语音听写输入
- 桌面叠加展示图表、电路图等可视解答

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  HeyMate, an open-source AI assistant for Mac
> L17: 3. Connect your AI in **Brain**, then hold Control + Option and ask “What am I looking at?” Release the keys to hea
> L62: Use **ChatGPT (Codex), Claude**, or **Custom API** with either format:

## 星数曲线

```mermaid
xychart-beta
    title "UmarSiddiqui/heymate 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-16", "2026-12-18", "2026-12-31"]
    y-axis "stars" 9 --> 14
    line [10, 11, 13, 13]
```

2026-12-06 10 → 2026-12-31 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `fe75a9647a15` · [字段定义](../../DATASET.md)*
