# gpdir16/tabyAgent

⭐ 18 · JavaScript · AGPL-3.0 · 推送 2026-11-04 · [GitHub](https://github.com/gpdir16/tabyAgent) · 个人维护

**Telegram 上的自主执行 AI Agent，任务可持续运行数小时**

基于 Node.js/Docker 运行的 Telegram AI Agent：用户给出任务后由其自主执行，即使耗时较长或中途出错也继续推进。内置记忆、技能、自我改进、定时任务、待办清单、网页浏览与 GUI 应用操作，均开箱即用。支持接入多家推理服务商与自定义 API 端点，可创建多个角色化 Agent，并通过加密保险库管理密钥。项目已进入维护模式，不再开发新功能，README 建议需要 Web UI 的用户迁移至 tabyBot。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任务自主执行，可在数小时跨度内处理中断与错误
- 记忆、技能、定时任务、网页浏览、GUI 操作开箱即用
- 多 Provider 接入（OpenAI/OpenRouter/Ollama 等）与自定义端点
- 加密密钥保险库，Agent 使用密钥但不接触明文

## 适用场景

- 在 Telegram 中让 AI 代理整理文件、汇总文档、管理日程
- 设置每日定时任务，如定时推送天气与待办
- 创建多个专职 Agent 分别处理不同类型任务

## 场景标签

`AI 助手` `浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: A more autonomous, more persistent, and easier alternative to OpenClaw/Hermes.
> L7: Give it a task and it will do it, even if it takes hours or things go wrong.
> L9: Memory, skills, self-improvement, scheduled tasks, todos, web browsing, and GUI apps work out of the box. No extra s
> L19: - **Everyday chat.** Get answers in Telegram. It accepts text, images, files, and almost any other format.
> L25: - **Run it anywhere.** Run it in a Docker container or on local Node.js. It supports macOS and Linux natively. Wind

## 星数曲线

```mermaid
xychart-beta
    title "gpdir16/tabyAgent 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-26 18 → 2026-12-25 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1a49ba70e605` · [字段定义](../../DATASET.md)*
