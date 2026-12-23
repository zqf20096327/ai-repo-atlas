# NaradaAI/narada-python-sdk

⭐ 10 · Python · 推送 2026-12-17 · [GitHub](https://github.com/NaradaAI/narada-python-sdk) · [官网](https://narada.ai) · 组织维护

**开发者 SDK：用自然语言驱动浏览器 UI agent 执行自动化任务**

Narada 官方 Python SDK，用于启动浏览器并运行 Narada UI agent 任务。通过 Agent/BrowserEnvironment 等 API 以自然语言指令发起网页搜索导航、数据提取、表单填写与文件下载；支持并行多窗口执行、GIF 动作录制、async/await。接入需创建 Narada API Key 并在浏览器中安装 Narada Enterprise 扩展登录账号；提供 Operator Memory 策略复用、文本选择器、Guardrails URL 白/黑名单、Control Room 自托管 worker 及多种环境（云浏览器、Remote、Lambda）。pip 安装，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言控制浏览器动作：搜索导航、数据提取、表单交互、文件下载
- 多种执行环境：BrowserEnvironment、Cloud/Remote/Lambda、自托管 Control Room worker
- Operator Memory 按步骤键复用执行策略，组织成员共享与更新
- Guardrails URL 白/黑名单与文本 agentic_selector、内置超时重试

## 适用场景

- 让 agent 从 arxiv 等网站自动下载文件
- 批量自动化网页表单填写与信息提取
- 企业内通过自托管 Control Room 向已注册 worker 派发浏览器任务
- 并行协调多个浏览器窗口执行任务并录制动作 GIF

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: The official Narada Python SDK that helps you launch browsers and run tasks with Narada UI agents.
> L48: You can use the SDK to launch browsers and run automated tasks using natural language instructions. For more exampl
> L167: - **Natural Language Control**: Send instructions in plain English to control browser actions

## 星数曲线

```mermaid
xychart-beta
    title "NaradaAI/narada-python-sdk 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-21 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `07518b51b9f7` · [字段定义](../../DATASET.md)*
