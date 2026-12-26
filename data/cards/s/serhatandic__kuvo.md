# serhatandic/kuvo

⭐ 77 · Rust · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/serhatandic/kuvo) · [官网](https://kuvo.run/code) · 个人维护

**给开发者一个运行多 AI 编码 bot 的桌面 harness**

Kuvo Code 是一个用 Rust/GPUI 构建的原生桌面应用，作为编码 agent 的 harness，兼容 macOS、Linux 与 Windows。核心机制：本地后台运行的 box 进程托管编码 agent（opencode 以未修改形式作为其中一个），bot 具备命名、定时唤醒、群聊与记忆能力，可部署到自有服务器独立运行；通过订阅登录、API key 或免费模型接入多种模型；支持 Git 变更审查、agent 使用的浏览器、SSH 添加多台机器。不接受外部 PR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- opencode 以未修改形式作为其编码 agent，另可并列运行 Claude Code、Codex 等
- bot 具备定时唤醒、群聊与记忆，可自托管在用户服务器上运行
- 支持订阅登录、API key 或免费模型，接入 OpenRouter 等多种模型来源
- 侧面板提供文件、终端、浏览器（含 agent 可操作的 Chrome for Testing）

## 适用场景

- 让多个具名 bot 分担构建守护、晨会汇报等固定任务
- 在一台桌面应用里管理多台机器上的编码 agent 会话
- 审查 agent 产生的 Git 变更并逐条提交或丢弃

## 场景标签

`编码 Agent` `多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L10: Kuvo Code is a native harness for coding agents that works with any
> L27: - **Bots.** AI teammates with a name, a look and one job each, like keeping

## 星数曲线

```mermaid
xychart-beta
    title "serhatandic/kuvo 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-26"]
    y-axis "stars" 75 --> 78
    line [76, 77, 77]
```

2026-11-27 76 → 2026-12-26 77（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7df67595629e` · [字段定义](../../DATASET.md)*
