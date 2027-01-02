# lk-eternal/lk-harness

⭐ 14 · TypeScript · 推送 2026-12-31 · [GitHub](https://github.com/lk-eternal/lk-harness) · [官网](https://lk-ai.top/harness) · 个人维护 · 中文 README

**本地桌面 Agent 宿主：在聊天软件里指挥电脑上的 Agent 干活**

Electron 桌面应用，Agent 在用户本机目录与仓库中执行任务。提供四个消息入口（应用内对话、手机端、飞书、微信）汇入同一会话，宿主程序负责消息投递、重试、打断与续聊等流程控制。引擎可换：接 Cursor SDK 或 OpenAI、Anthropic、DeepSeek 等 API 及自定义兼容网关。内置 22 个 MCP 工具管理应用自身，支持定时任务、会话记忆、访客权限限制。需电脑保持开机运行，macOS 版未经公证，iOS 无安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个入口同一条会话：应用内、手机、飞书、微信
- 引擎可换：Cursor SDK / 多家大模型 API / 自定义兼容网关
- 消息至少投递一次：Agent 异常退出后未确认消息会重投
- 内置 22 个 MCP 工具，可用对话指令管理应用本身

## 适用场景

- 离开电脑时通过飞书或微信远程指挥本机 Agent
- 手机端扫码配对查看 Agent 进度并预览产出文件
- 用 Cron 定时任务或 AI 自排程安排自动化执行

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10: LK Harness 是装在你电脑上的桌面应用。Agent 在你自己的目录和仓库里干活；你在应用内对话页、手机、飞书或微信里发一句话就能指挥它，过程实时回传，要拿主意时点一下就继续。
> L25: - **宿主管流程，AI 管干活。** 消息投递、重试、打断、续聊由应用的代码保证，不靠提示词。
> L203: - **Electron 应用**：配置界面、对话页、Agent 会话调度、定时任务、项目管理、手机端网关。

## 星数曲线

```mermaid
xychart-beta
    title "lk-eternal/lk-harness 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `53ccaffdfa32` · [字段定义](../../DATASET.md)*
