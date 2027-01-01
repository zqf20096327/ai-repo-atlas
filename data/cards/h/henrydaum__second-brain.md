# henrydaum/second-brain

⭐ 709 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/henrydaum/second-brain) · 个人维护

**自托管 AI agent 操作系统：微内核+插件扩展自身能力**

自托管的 AI agent，采用微内核架构：内核约 10,300 行标准库 Python，负责安全策略；agent 循环、模型后端、浏览器、终端与 Web 前端均为插件，可热加载/替换/删除。内置共享浏览器（人在回路接管）、后台任务与定时提醒、通过对话让 agent 编写新插件实现自我扩展。零第三方依赖，模型后端直连各厂商 API。MIT 许可，个人项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 微内核 + 插件：内核约 10,300 行纯标准库 Python，插件保存即热加载
- 与 agent 共享真实 Chrome 浏览器，多设备实时查看并可人工接管
- 支持 ChatGPT 计划登录及多家模型 API 与本地 Ollama/LM Studio
- 单一调用链安全模型：策略按链路判定 free/ask/never，约 435 个测试

## 适用场景

- 让 agent 自主浏览网页、处理后台任务并推送手机通知
- 通过对话让 agent 为自己编写新插件和页面
- 在本地用自有模型跑一个可审计的私人 AI 助手

## 场景标签

`浏览器自动化` `AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Second Brain is a self-hosted AI agent built like an operating system. This GitHub repository comes with two parts: 
> L107: - **A microkernel.** The kernel is about 10,300 lines of standard library Python. Everything else is a plugin in `
> L21: **Any model you like.** Sign in with a ChatGPT plan and no API key, or use Claude, OpenAI, Gemini, OpenRouter, Deep

## 星数曲线

```mermaid
xychart-beta
    title "henrydaum/second-brain 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 690 --> 710
    line [691, 693, 694, 695, 696, 698, 701, 704, 705, 706, 707, 709, 709]
```

2026-12-03 691 → 2027-01-01 709（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `7b95c91df769` · [字段定义](../../DATASET.md)*
