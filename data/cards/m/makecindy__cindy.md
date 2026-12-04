# makecindy/cindy

⭐ 10,961 · TypeScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/makecindy/cindy) · [官网](https://cindy.app) · 组织维护 · 中文 README

**开源开箱即用的 AI Agent，跨电脑与手机执行真实任务**

Apache-2.0 开源的 AI Agent 客户端，覆盖 macOS/Windows/Linux/iOS/Android，以用户的电脑作为服务器，无需自建后端。核心机制：可中途在 Claude Code、Codex、Pi 等 harness 间切换并交接任务上下文；模型可接已有订阅、自有 API key、本地模型（Ollama/llama.cpp/LM Studio）或官方模型服务；支持多 Agent 团队并行（Git worktree）、PR 跟进、远程桌面、聊天渠道接入、自动化调度、记忆与 Skill 扩展。客户端免费，模型用量按各提供方计费。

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

- 任务中途切换 harness（Claude Code/Codex/Pi）并交接上下文
- 本地模型支持：可配置 Ollama 或 llama.cpp，或使用 LM Studio
- 多设备共享 provider 配置，手机端内置远程桌面操控电脑
- lead agent 带多 Worker 并行编码，可选独立 Git worktree

## 适用场景

- 在电脑上发起任务后用手机继续推进或接管屏幕
- 在同一界面里使用已有的 Claude/ChatGPT 订阅或本地模型
- 让多 Agent 团队并行完成编码任务并跟进 PR 状态
- 通过微信/飞书/Slack 等聊天工具给 Agent 派活

## 场景标签

`多智能体` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L12: Cindy is a **free, open-source (Apache-2.0) AI agent for your computers and phone**.
> L29: |**Phone & remote**|iOS and Android apps: continue any task, browse its files, start long-running goals, and use **
> L31: |**Models**|Existing Claude and ChatGPT/Codex plans, your own API keys, local models (Cindy can set up Ollama or ll

## 星数曲线

```mermaid
xychart-beta
    title "makecindy/cindy 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 3216 --> 11665
    line [8818, 8903, 3920, 9519, 9735, 9831, 9953, 10058, 10119, 10168, 10224, 10258, 10286, 10302, 10331, 10361, 10408, 10494, 10631, 10696, 10735, 10765, 10804, 10843, 10910, 10961]
```

2026-11-01 8,818 → 2026-12-04 10,961（+2,143）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `0ee19e557635` · [字段定义](../../DATASET.md)*
