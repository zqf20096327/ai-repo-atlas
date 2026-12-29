# jush-ai/jush

⭐ 34 · Rust · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/jush-ai/jush) · [官网](https://jush.ai) · 组织维护

**自托管网页 AI agent：服务器存对话，任务跑在你多台机器上**

Jush 是部署在自己服务器上的网页版 AI agent：服务器集中保存所有对话，执行由各设备上的 runner 完成，可在云端 Linux 沙箱或 macOS/Windows/Linux 机器上运行，关闭浏览器后任务继续并通知结果。能力覆盖代码编辑、网页检索、浏览器自动化（驱动 Chrome）、iOS/Android 应用测试、多 agent 协作与定时任务。模型侧支持订阅账号与 API 两种接入。自带 Rust 实现的 bash 兼容 shell 作为统一工具接口。以 Docker Compose、Railway/Render/Fly.io 一键部署或 Linux 安装脚本分发，处于早期开发阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 服务器存对话，runner 分散执行，跨设备接续同一会话
- 自研 shell 作为统一工具接口，浏览器/设备/子 agent 均为 jush 命令
- 支持订阅账号（Claude/ChatGPT/Grok Build）与任意 API 接入，任务中途可切换模型
- 多 agent 并行、cron 定时唤醒、会话间互相通信

## 适用场景

- 让 agent 在自己的 Mac/Windows/Linux 机器上跨机执行构建与测试
- 在手机浏览器上查看和接续家中服务器上的 agent 任务
- 在私有沙箱中做网页调研、浏览器自动化与文件处理

## 场景标签

`多智能体` `浏览器自动化` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L14: Jush is a web-based AI agent you host on your own server. Open it in any
> L94: Jush doesn't wrap Claude Code or Codex: its own runtime drives every model.
> L123: - **The server runs the agent, runners do the work**: each runner connects

## 星数曲线

```mermaid
xychart-beta
    title "jush-ai/jush 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-20", "2026-12-22", "2026-12-29"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34, 34]
```

2026-11-30 32 → 2026-12-29 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f5f2605d49c0` · [字段定义](../../DATASET.md)*
