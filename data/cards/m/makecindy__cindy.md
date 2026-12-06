# makecindy/cindy

⭐ 11,007 · TypeScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/makecindy/cindy) · [官网](https://cindy.app) · 组织维护 · 中文 README

**开箱即用的跨设备 AI Agent 客户端，手机接管电脑干活**

Cindy 是 Apache-2.0 的开源 AI Agent 客户端（桌面 Electron + 移动 Expo/React Native，pnpm monorepo），面向在个人电脑和手机上让 Agent 执行实际任务的用户。核心机制：同一账户下设备互为服务器、无需自托管；任务中可切换 Claude Code/Codex/Pi 等 harness 并交接上下文；支持多模型接入（订阅、自有 API key、Ollama/llama.cpp/LM Studio 本地模型或官方模型服务）；多 Agent 团队可在 Git worktree 中并行开发，并跟踪 PR/CI。提供

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任务中途切换 harness（Claude Code/Codex/Pi），带工作交接机制
- 手机端内置远程桌面与文件浏览，电脑即服务器无需自托管
- 多 Agent 团队并行开发，支持 Git worktree、reviewer/tester 角色
- 接入 WeChat/飞书/钉钉/Slack/Telegram 等聊天渠道与自动化调度

## 适用场景

- 在电脑上开始任务，用手机继续对话或远程接管操作
- 已订阅 Claude Code/Codex，想统一入口并按任务切换引擎
- 让一组 Agent 在多个 worktree 并行写代码并跟进 PR
- 通过聊天软件给 Agent 派任务、设置定时自动化

## 场景标签

`AI 助手` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L12: Cindy is a **free, open-source (Apache-2.0) AI agent for your computers and phone**.
> L31: |**Models**|Existing Claude and ChatGPT/Codex plans, your own API keys, local models (Cindy can set up Ollama or ll
> L143: This repository contains Cindy's open-source **desktop and mobile clients** and

## 星数曲线

```mermaid
xychart-beta
    title "makecindy/cindy 星数(近 26 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 3212 --> 11715
    line [3920, 9519, 9735, 9831, 9953, 10058, 10119, 10168, 10224, 10258, 10286, 10302, 10331, 10361, 10408, 10494, 10631, 10696, 10735, 10765, 10804, 10843, 10910, 10961, 10993, 11007]
```

2026-11-06 3,920 → 2026-12-06 11,007（+7,087）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c9f12b7fada5` · [字段定义](../../DATASET.md)*
