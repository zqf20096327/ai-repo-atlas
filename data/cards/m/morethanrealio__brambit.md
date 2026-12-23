# morethanrealio/brambit

⭐ 25 · JavaScript · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/morethanrealio/brambit) · 组织维护

**自托管多用户个人 AI 助手引擎，支持网页与多渠道聊天**

运行在自己服务器上的个人 AI 助手引擎：每名用户拥有独立账号、助手、记忆与代码沙箱（每账号一容器）。助手在 Web、Telegram、WhatsApp、邮件与 Slack 中应答，使用 Google/Microsoft/GitHub 及远程 MCP 连接器，可托管小应用并执行定时任务。模型由用户自选：任何 OpenAI 兼容 API 或 Gemini，配置在 models.yaml 中。AGPL-3.0 许可；WhatsApp/Slack 需注册 Meta/Slack 应用与公网地址。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多用户共享一台服务器，每账号独立沙箱容器并有隔离测试
- 写操作与发送前需确认，确认持久化并在执行前复核
- models.yaml 按任务配置模型与 fallback，接入任意 OpenAI 兼容服务
- 插件机制扩展品牌、页面与消费限额等端口，无需改动核心

## 适用场景

- 家庭或团队共享一个自托管 AI 助手实例
- 在 Telegram/WhatsApp/Slack 中使用同一个助手
- 用自己的 API key 和模型驱动日常助理任务
- 让助手在沙箱中运行代码并定时执行任务

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: Brambit is software that runs on your own server and gives every person in a family,
> L22: scheduled routines. You pick the model: any provider compatible with the OpenAI API,
> L163: Brambit ships no model of its own. The choice lives in `models.yaml`, a commented

## 星数曲线

```mermaid
xychart-beta
    title "morethanrealio/brambit 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-29", "2026-12-23"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-21 24 → 2026-12-23 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `160de7e5aae2` · [字段定义](../../DATASET.md)*
