# elreco/opendive

⭐ 209 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/elreco/opendive) · [官网](https://elreco.github.io/opendive/) · 组织维护 · 中文 README

**开源桌面代理：语音或文本控制 Windows/macOS/Linux 应用**

面向 Windows、macOS 与 Linux 的开源桌面代理，可读取窗口、点击控件、在应用间切换并输入内容。简单命令本地执行，长任务可经 Codex 连接 ChatGPT、连接 Gemini Live，或用 Ollama 与 Whisper 离线运行。提供 Dry run 预览、Background 单窗口、Drive 前台控制、Guide 视觉帮助四种模式，内置本地 MCP server 供编码代理接入，每次屏幕图像与桌面操作需单独批准。桌面端提供 Windows 安装包，macOS/Linux 需检查权限或从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四种控制模式：Dry run 预览、Background、Drive、Guide
- 本地 MCP server（stdio）将桌面接入编码代理
- 支持 GPT-Live 1.2 连续主屏视频与双向语音（需另计费的 OpenAI API key）
- 本地命令（open/scroll/press 等）无需调用模型即可执行

## 适用场景

- 用语音让代理跨应用完成表格到流程图等任务
- 把编码助手通过 MCP 接到桌面上操作应用
- 离线环境下用本地模型和 Whisper 控制桌面

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L7: OpenDive is a free, open-source desktop agent for **Windows, macOS and Linux**. Ask it to work across the apps you a
> L55: Connect your coding assistant to the desktop with OpenDive’s local MCP server over stdio. Each screen image and des
> L124: OpenDive is an independent open-source alternative to OpenAI Skydive. You choose the model, speech engine and shar

## 星数曲线

```mermaid
xychart-beta
    title "elreco/opendive 星数(近 15 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 31 --> 223
    line [47, 68, 75, 92, 116, 130, 146, 147, 157, 167, 177, 199, 201, 207, 207]
```

2026-12-18 47 → 2027-01-02 207（+160）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `e6c2577ab51a` · [字段定义](../../DATASET.md)*
