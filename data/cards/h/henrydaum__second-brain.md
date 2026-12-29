# henrydaum/second-brain

⭐ 707 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/henrydaum/second-brain) · 个人维护

**自托管的微内核架构 AI agent 框架，插件化扩展**

自托管的 AI agent 框架，采用微内核+插件架构：内核约 10,700 行标准库 Python，负责安全调度；agent 循环、浏览器、模型后端、聊天界面等均为可替换插件。支持与 agent 共享真实 Chrome 浏览器、后台定时任务、在对话中让 agent 编写新插件并热加载。安全策略按调用链判定 free/ask/never，零第三方依赖。需 Python 3.12 与 git，从源码 git clone 运行，支持 Windows/macOS/Linux，可经 Tailscale 在手机主屏使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 微内核架构：约 10,700 行标准库 Python 内核，全部功能为插件
- 零依赖设计：无 pip/npm 安装，模型后端直接对接各提供商 API
- 插件热加载：保存即加载，可让 agent 在聊天中编写新插件
- 调用链安全策略：按链路判定 free/ask/never，无人值守默认拒绝

## 适用场景

- 自托管一个可扩展的 AI agent 助手
- 让 agent 操控本机 Chrome 完成浏览与自动化任务
- 通过编写插件为 agent 添加自定义能力
- 通过手机远程使用家庭内网的 agent

## 场景标签

`Agent 框架` `浏览器自动化` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: Second Brain is a self-hosted AI agent built like an operating system. This GitHub repository comes with two parts: 
> L21: **Any model you like.** Sign in with a ChatGPT plan and no API key, or use Claude, OpenAI, Gemini, OpenRouter, Deep
> L74: - **A microkernel.** The kernel is about 10,700 lines of standard library Python. Everything else is a plugin in `b

## 星数曲线

```mermaid
xychart-beta
    title "henrydaum/second-brain 星数(近 14 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 690 --> 708
    line [693, 692, 691, 693, 694, 695, 696, 698, 701, 704, 705, 706, 707, 707]
```

2026-11-30 693 → 2026-12-29 707（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `54bd4909389b` · [字段定义](../../DATASET.md)*
