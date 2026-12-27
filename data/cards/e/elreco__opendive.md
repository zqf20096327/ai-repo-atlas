# elreco/opendive

⭐ 167 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/elreco/opendive) · [官网](https://elreco.github.io/opendive/) · 个人维护

**开源桌面 agent：语音/文本控制 Windows/macOS/Linux 应用**

跨 Windows、macOS 与 Linux 的开源桌面 agent，可读取窗口、点击控件、切换应用并输入文字。提供 Dry run 预览、Background 单窗口、Drive 前台控制与 Guide 四种模式；简单命令本地直接执行，长任务可接 ChatGPT（经 Codex，可订阅账号免 API key）、Gemini Live、OpenRouter 或本地 Ollama/Whisper。每次屏幕图像与桌面操作需单独批准，带会话历史记录。可从 Microsoft Store 获取安装包或从源码构建（Node.js 24）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音或文本驱动桌面操作，内置命令无需调用模型即可执行
- 四种模式：Dry run 预览 / Background 单窗口 / Drive 前台 / Guide 视觉辅助
- 支持 ChatGPT（Codex 订阅接入）、Gemini Live、OpenRouter 及本地 Ollama+Whisper
- 本地 MCP server（stdio）供编码 agent 连接桌面

## 适用场景

- 用语音把 Google Sheets 数据整理成 Excalidraw 流程图
- 让 agent 跨应用完成过滤订单、起草报告等桌面任务
- 本地离线运行视觉模型和语音识别处理屏幕内容
- 把编码助手通过 MCP 接入桌面执行操作

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L7: OpenDive is a free, open-source desktop agent for **Windows, macOS and Linux**. Ask it to work across the apps you a
> L39: The desktop companion has four modes. Choose **Dry run** to preview actions, **Background** to target one window, *
> L117: ## OpenDive vs. OpenAI Skydive

## 星数曲线

```mermaid
xychart-beta
    title "elreco/opendive 星数(近 10 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 35 --> 179
    line [47, 68, 75, 92, 116, 130, 146, 147, 157, 167]
```

2026-12-18 47 → 2026-12-27 167（+120）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `dd284a72b401` · [字段定义](../../DATASET.md)*
