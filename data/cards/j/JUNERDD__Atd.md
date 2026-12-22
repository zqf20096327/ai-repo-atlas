# JUNERDD/Atd

⭐ 67 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/JUNERDD/Atd) · [官网](https://atd.best) · 个人维护

**macOS 开源 AI 桌面代理：对话、截屏、操作电脑与自动化任务**

面向 macOS 15+（Apple silicon 与 Intel）的桌面 AI 代理应用，以 DMG 安装包分发，内置运行环境无需安装 Node.js。核心机制：选中文本、截图、屏幕录制或快捷键 ⌘⇧Space 发起对话；支持云 API key、账号登录或本地端点接入模型；通过插件市场连接技能、子代理与 MCP 服务器；提供 Computer use（控制网站与 Mac 应用）、自动化调度、My apps 个人小工具与任务面板审批流。屏幕捕获需授予辅助功能与录屏权限。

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

- 支持云端、本地与自定义模型接入（Ollama/LM Studio/llama.cpp/vLLM 本地运行时）
- Computer use：经授权后操作网站与 Mac 应用，提供独立浏览器环境
- 插件市场与插件开发：技能、命令、子代理、MCP 服务器、主题等
- 自动化：定时任务、文件夹触发、空闲时运行与记忆整合

## 适用场景

- 用自然语言让代理在浏览器或 Mac 应用中完成表单填写等操作
- 选中任意文本就地提问、改写或运行命令
- 定时或按文件夹变化自动执行工作流
- 通过插件接入外部服务并管理 MCP 工具

## 场景标签

`AI 助手` `GUI 自动化` `浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **A quiet, open-source AI desktop agent for macOS** — _anything, anytime, anywhere, to do._
> L51: - **Use your models.** Connect cloud, local, and custom providers—including ChatGPT plan sign-in, API keys, cloud s
> L57: - **Work across websites and apps.** Let a task request access to the websites and Mac apps it needs. Websites run 

## 星数曲线

```mermaid
xychart-beta
    title "JUNERDD/Atd 星数(近 11 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29", "2026-12-07", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 56 --> 68
    line [58, 57, 58, 59, 61, 62, 64, 65, 66, 67, 67]
```

2026-11-23 58 → 2026-12-22 67（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `14fca4913b64` · [字段定义](../../DATASET.md)*
