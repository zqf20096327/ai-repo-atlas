# abhinv98/blink

⭐ 7 · HTML · MIT · 推送 2026-12-22 · [GitHub](https://github.com/abhinv98/blink) · [官网](https://use2blink.dev) · 个人维护

**macOS 语音/文本控制电脑的开源 agent，本地命令免 LLM**

面向 macOS 用户的计算机使用 agent：按住右 Option 说话即可切换标签页、打开应用、滚动、点击控件等内置命令，不经 LLM、无需 API key；需要推理的请求可配置 Anthropic key 交给 Claude（Haiku/Sonnet 分工），或将本地 MCP server 接入 Claude Desktop 调用 Mac 工具。Swift 助手经 macOS Accessibility 读取控件，TypeScript 路由器本地分发命令；发送、删除、支付等动作前强制确认。仅支持 macOS 14+，需 Node.js 23.6+，Windows 版在计划中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置命令本地执行，无需 LLM 或 API key
- 语音输入可选 Apple 识别或本地 whisper.cpp 多语言检测
- 本地 MCP server 供 Claude Desktop 调用窗口文本、截图与交互工具
- 发送/删除/支付前确认机制与请求审计日志

## 适用场景

- 免手操作通过语音切换应用、打开网页、查找页面内容
- 无订阅成本地执行日常 Mac 操作
- 让 Claude Desktop 操控 Mac 完成需要推理的任务

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Control your Mac by voice or text.** Hold Right Option, say “Go back to the GitHub tab” and release. Blink finds t
> L5: Blink is GroundUP’s open-source alternative to OpenAI Skydive. A Swift helper reads controls through macOS Accessibi
> L21: - With an API key, other requests and some failed native actions can go to Claude (Haiku for quick jobs, Sonnet for

## 星数曲线

```mermaid
xychart-beta
    title "abhinv98/blink 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-22", "2026-12-25"]
    y-axis "stars" 5 --> 8
    line [6, 7, 7]
```

2026-12-19 6 → 2026-12-25 7（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7e4eef000900` · [字段定义](../../DATASET.md)*
