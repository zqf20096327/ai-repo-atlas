# yawarabbassss/OpenSky

⭐ 3 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/yawarabbassss/OpenSky) · 个人维护

**用语音或文字指挥 AI 操作桌面的开源助手**

OpenSky 是一个 MIT 许可的开源桌面 computer-use 代理，覆盖 Windows/macOS/Linux。用户用自然语言（打字或语音）下达任务，代理读取屏幕、模拟鼠标键盘操作，并在发送、删除、支付等风险动作前请求批准。支持 OpenAI、Claude、Gemini、OpenRouter、DeepSeek 及 Ollama/LM Studio 本地模型；提供自然语言工作流（支持定时与重试）、浏览器端控制中心、按应用权限屏蔽、审计日志、MCP 服务器等机制。当前为早期版本，从源码安装，Linux(X11) 端到端测试，Windows/Mac 客户端为预览。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过屏幕读取与鼠标键盘操作驱动无 API 的应用，风险动作前需人工批准
- 支持多家云端模型与本地模型（Ollama/LM Studio），可离线运行且数据不出本机
- 自然语言工作流编排，支持 {month} 等占位符、定时调度与失败续跑
- 提供 MCP 服务器，Claude Code/Codex/Cursor 可经其操控桌面

## 适用场景

- 跨应用数据录入与报表整理，例如筛选表格、汇总并发邮件
- 每周重复的后台操作流程定时自动化
- 需要审批把关的邮件/消息代发
- 用 guide 模式学习新软件的操作步骤

## 场景标签

`GUI 自动化` `语音 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12: **OpenSky is a free, open-source AI desktop agent.** Tell it what to do in plain words, by typing or by voice. It l
> L24: OpenSky works through the screen, like a person, so it can use apps that have no API. Before a risky click it stops

## 星数曲线

```mermaid
xychart-beta
    title "yawarabbassss/OpenSky 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `90930aca80ac` · [字段定义](../../DATASET.md)*
