# makecindy/cindy

⭐ 11,442 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/makecindy/cindy) · [官网](https://cindy.app) · 组织维护 · 中文 README

**开源开箱即用的 AI Agent：电脑与手机协同完成实际任务**

Cindy 是一个 Apache-2.0 的开源 AI Agent 客户端，覆盖 macOS/Windows/Linux/iOS/Android。它把 Claude Code、Codex、Pi 作为可切换的 agent 引擎，任务中途可交接给另一引擎；支持自有订阅、API key、本地模型（Ollama/llama.cpp/LM Studio）或官方模型服务。多设备接续会话、手机端内置远程桌面控制电脑，主 agent 可拆分任务给并行 Workers（Git worktree 隔离），并跟踪 PR 的 CI、评论与合并状态。客户端免费，官方构建含 TapDB 匿名统计，可关闭；Skip Sign-In 模式仅运行本地 agent。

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

- 任务中途切换 Claude Code/Codex/Pi 引擎并交接上下文
- 手机接续电脑任务，内置远程桌面操作计算机
- lead agent 并行拆分任务，支持 Git worktree 与 reviewer/tester 角色
- 接入 WeChat/飞书/钉钉/Slack/Telegram 等聊天渠道与 cron/webhook 自动化

## 适用场景

- 在电脑上启动任务，出门后用手机继续并查看文件
- 用已有 Claude/ChatGPT 订阅或本地模型驱动 agent 编码
- 让主 agent 带多个 Worker 并行完成大型改动并跟进 PR
- 通过聊天软件给 agent 派活并设置定时自动化

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L12: Cindy is a **free, open-source (Apache-2.0) AI agent for your computers and phone**.
> L30: |**Switch harness mid-task**|Claude Code, Codex and Pi are installed for you. Start with one, hand the task to anot
> L31: |**Models**|Existing Claude and ChatGPT/Codex plans, your own API keys, local models (Cindy can set up Ollama or ll

## 星数曲线

```mermaid
xychart-beta
    title "makecindy/cindy 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 10400 --> 11536
    line [10494, 10631, 10696, 10735, 10765, 10804, 10843, 10910, 10961, 10993, 11007, 11033, 11080, 11139, 11171, 11196, 11208, 11218, 11237, 11247, 11292, 11314, 11326, 11342, 11371, 11391, 11442]
```

2026-11-25 10,494 → 2026-12-24 11,442（+948）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `a6aa2c4d96df` · [字段定义](../../DATASET.md)*
