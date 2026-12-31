# loperdev/wingsuit

⭐ 585 · Swift · MIT · 推送 2026-12-17 · [GitHub](https://github.com/loperdev/wingsuit) · [官网](https://www.fyltre.ai) · 组织维护

**Mac 语音控制 AI agent，开源替代 OpenAI Skydive**

面向 macOS 用户的语音控制 agent：按住 ⌃⌥Space 说出指令后，通过 macOS Accessibility 读取应用真实按钮与字段，代为操作日历、邮件、浏览器、文件与文档；日常命令本机识别、无需模型，复杂任务交给 Claude/OpenAI/OpenRouter 或本机 Ollama/LM Studio 模型。付款、删除、发送前询问，Esc 两次全停。需 macOS 26 与 Apple silicon，提供签名安装包，也可自行构建；Windows/Linux 暂无计划。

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

- 日常命令本机即时识别，无需模型与密钥
- 通过 macOS Accessibility 读取真实控件并多步操作
- 支持 Claude/OpenAI/OpenRouter/本机 Ollama、LM Studio
- 敏感操作前强制询问，支持 MCP 供其他 AI 工具驱动

## 适用场景

- 动口让 Mac 移动日历会议、写邮件、查航班
- 整理发票文件夹、批量重命名与归档文件
- 无云端上传的本地语音控制 Mac

## 场景标签

`语音 Agent` `GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L6: An AI agent that uses your Mac for you when you ask out loud.
> L86: - **Longer jobs get a "Wilco".** Wingsuit reads the app's real buttons and fields through macOS Accessibility, plan
> L125: |**Claude** (default: Haiku 5.5)|Anthropic|Yes, the most|

## 星数曲线

```mermaid
xychart-beta
    title "loperdev/wingsuit 星数(近 7 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 561 --> 587
    line [563, 571, 577, 582, 583, 585, 585]
```

2026-12-23 563 → 2026-12-31 585（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0a867c6e5375` · [字段定义](../../DATASET.md)*
