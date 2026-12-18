# JUNERDD/Atd

⭐ 65 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/JUNERDD/Atd) · [官网](https://atd.best) · 个人维护

**macOS 开源 AI 桌面 Agent：对话、电脑操作与 MCP 工具**

面向 macOS 15+（Apple silicon 与 Intel）的桌面 AI Agent 应用：通过 ⌘⇧Space 呼出面板，将云端或本地模型、MCP 工具、插件、computer use 与本地上下文整合到一个小型桌面面板中。支持选中文字、截图/录屏标注、Chrome 页面提问、任务流式跟踪、自动化调度（定时/文件夹触发/空闲运行）与个人小应用构建。以 DMG 安装包分发，经 Apple 签名公证，无需安装 Node.js。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持接入云端/本地模型：ChatGPT 登录、API key、Ollama、LM Studio、llama.cpp、vLLM
- Computer use：经用户授权操作网站与 Mac 应用，Chrome 扩展限定自身标签组
- 截图标注、长图拼接、带步骤检测的录屏与本地解说
- 插件系统（skills/subagents/MCP/hooks）与定时、文件夹触发的自动化

## 适用场景

- 在桌面随时呼出面板向模型提问并附截图或文件
- 让 Agent 在授权范围内操作网页和 Mac 应用完成任务
- 配置定时或文件夹触发的自动化工作流

## 场景标签

`AI 助手` `GUI 自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **A quiet, open-source AI desktop agent for macOS** — _anything, anytime, anywhere, to do._
> L51: - **Use your models.** Connect cloud, local, and custom providers—including ChatGPT plan sign-in, API keys, cloud s

## 星数曲线

```mermaid
xychart-beta
    title "JUNERDD/Atd 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-11-28", "2026-11-29", "2026-12-07", "2026-12-12", "2026-12-17", "2026-12-18"]
    y-axis "stars" 56 --> 66
    line [58, 57, 58, 59, 61, 62, 64, 65]
```

2026-11-21 58 → 2026-12-18 65（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b5602ab9905a` · [字段定义](../../DATASET.md)*
