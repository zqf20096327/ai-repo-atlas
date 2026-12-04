# JUNERDD/Atd

⭐ 59 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/JUNERDD/Atd) · [官网](https://atd.best) · 个人维护

**macOS 开源 AI 桌面 Agent：模型、MCP、computer use 集于一个面板**

面向 macOS 15+（Apple silicon 与 Intel）的开源桌面 AI Agent 应用。通过 ⌘⇧⇧Space 唤起面板，支持选中文本、截图/录屏标注、文件附件等上下文输入，接入云端或本地模型与 MCP 工具，执行 computer use（网页与 Mac 应用操作）、定时/触发自动化、子 Agent、技能与个人小应用构建。自带运行时无需 Node.js；DMG 安装包经 Apple 签名公证；MIT 许可，内嵌组件保留各自许可证。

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

- 接入云端、本地（Ollama/LM Studio/llama.cpp/vLLM）与自定义 provider，可保存模型别名
- Computer use：请求授权后在网页与 Mac 应用中执行指针/键盘操作
- 自动化：定时提示、文件夹变更触发、空闲时运行，内存每日整理
- 截图标注、选中文本就地改写、个人应用（My apps）构建

## 适用场景

- 在任意应用中选中文本就地调用 AI 改写或解答
- 让 Agent 代为操作网页和 Mac 应用完成任务
- 定时或基于文件夹变化自动执行工作流
- 把日常小工具描述成可反复打开的个人应用

## 场景标签

`GUI 自动化` `AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **A quiet, open-source AI desktop agent for macOS** — _anything, anytime, anywhere, to do._
> L50: - **Use your models.** Connect cloud, local, and custom providers—including ChatGPT plan sign-in, API keys, cloud s

## 星数曲线

```mermaid
xychart-beta
    title "JUNERDD/Atd 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-11-28", "2026-11-29", "2026-12-04"]
    y-axis "stars" 56 --> 60
    line [58, 57, 58, 59, 59]
```

2026-11-21 58 → 2026-12-04 59（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1717564148f4` · [字段定义](../../DATASET.md)*
