# elreco/opendive

⭐ 92 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/elreco/opendive) · [官网](https://elreco.github.io/opendive/) · 个人维护

**开源桌面 agent：语音或文本控制 Windows/macOS/Linux 应用**

跨 Windows、macOS 和 Linux 的开源桌面 agent，读取窗口、点击控件、切换应用并输入内容；简单命令本地执行，长任务可接入 ChatGPT（Codex 订阅登录，无需 API key）、Gemini Live、OpenRouter 或本地 Ollama/Whisper。内置命令与模型路径均通过 Cua Driver 执行桌面输入；提供动作模拟预览、逐步审批、MCP 本地服务器、后台窗口操作与会话活动记录。Windows 提供 Microsoft Store 与 GitHub 安装包，源码需 Node.js 24 构建。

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

- 语音或文本控制三平台应用，简单命令本地直接执行
- 多连接方式：Codex 订阅登录、Gemini Live、OpenRouter、本地 Ollama+Whisper
- 动作模拟预览与每次桌面调用单独审批的安全机制
- 内置本地 MCP 服务器，供 stdio 编码 agent 接入

## 适用场景

- 用一句话完成跨应用操作，如把订单录入费用表并起草报销邮件
- 完全离线环境下用本地视觉模型和 Whisper 控制桌面
- 让编码 agent 通过 MCP 服务器查看屏幕并执行桌面操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: OpenDive is a free, open-source desktop agent for **Windows, macOS and Linux**. Ask it to work across the apps you a
> L98: Try `open Firefox`, `scroll down` or `press space`. Built-in commands can act immediately without calling a model. 

## 星数曲线

```mermaid
xychart-beta
    title "elreco/opendive 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 43 --> 96
    line [47, 68, 75, 92]
```

2026-12-18 47 → 2026-12-21 92（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e7222d697a43` · [字段定义](../../DATASET.md)*
