# fathah/hermes-desktop

⭐ 14,683 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/fathah/hermes-desktop) · [官网](https://hermesone.org) · 组织维护 · 中文 README

**Hermes Agent 的原生桌面客户端：安装、配置与对话一站式管理**

社区维护的原生桌面应用，用于安装、配置并与 Hermes Agent 交互，替代手工管理 CLI。首启引导选择本地或远程后端，本地模式运行官方安装脚本（依赖 Git、uv、Python 3.11+），文件存于 ~/.hermes；提供流式聊天界面、22 个斜杠命令、会话搜索（SQLite FTS5）、多 Profile 隔离、14 个工具集、记忆系统、SOUL.md 人格编辑、cron 定时任务与 16 个消息平台网关。以安装包分发，支持自动更新；项目处于活跃开发期。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 4.7 天,年发版 48,81 位贡献者
- 涨星:近 1 天 **+4**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 1,860,079(48 个 release)
- 平台:WINDOWS · 协议:OPENAI-API / OLLAMA

## 能力要点

- 首启引导安装 Hermes Agent 并解析依赖（Git/uv/Python 3.11+）
- 本地（127.0.0.1:8642）与远程 API 服务器双模式，SSE 流式输出
- 16 个消息平台网关（Telegram/Slack/微信/飞书等）与 cron 定时任务
- API key 支持 env 与 command 两种 secrets provider，可接 KeePassXC/GnuPG/1Password 等

## 适用场景

- 一站式安装、配置并图形化管理 Hermes Agent
- 通过 Telegram/Slack/飞书等平台接入同一 agent
- 在本地 OpenAI 兼容端点（LM Studio/Ollama/vLLM/llama.cpp）上运行对话
- 用 cron 定时任务向多个渠道投递 agent 结果

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L26: Hermes One is a community maintained native desktop app for installing, configuring, and chatting with Hermes Agent
> L28: Instead of managing the CLI by hand, the app walks through install, provider setup, and day-to-day usage in one pla

## 星数曲线

```mermaid
xychart-beta
    title "fathah/hermes-desktop 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 14537 --> 14696
    line [14550, 14561, 14569, 14571, 14574, 14577, 14584, 14588, 14598, 14608, 14610, 14612, 14614, 14622, 14629, 14639, 14645, 14647, 14658, 14664, 14673, 14677, 14678, 14683, 14683]
```

2026-11-08 14,550 → 2026-12-08 14,683（+133）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `f9b36cb66aea` · [字段定义](../../DATASET.md)*
