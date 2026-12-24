# gsthong/Followthrough

⭐ 3 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/gsthong/Followthrough) · 个人维护

**越南语优先的 AI 承诺执行工作台：会话转可核验任务**

自托管的团队任务工作台，将会议、聊天、语音录音与截图提取为带证据引用的规范任务、决策与依赖关系，通过 UUID 唯一标识与可审计事件链避免跨来源重复建单；人工作编辑可锁定字段防止 AI 覆盖，支持撤销补偿事务。内置 4 通道越英双语混合检索（RRF）与确定性策略/版本化变更引擎，作者报告在 120 事件越南语基准上重复避免率 88.89%。技术栈为 FastAPI + PostgreSQL + Next.js，提供 Slack/Trello/Google Calendar/Discord/Telegram 连接器与个人 .ics 日历导出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次 AI 提案附逐字引用与字符偏移证据，链接到不可变 SourceEvent
- 4 通道 Vi–En 混合检索（RRF）+ 版本化变更引擎防重复任务
- 全开源自托管：Ollama qwen2.5:7b + nomic-embed-text + 本地 faster-whisper，零付费 API key
- 接入 Slack/Trello/Google Calendar/Discord/Telegram 连接器

## 适用场景

- 把会议与聊天中的口头承诺沉淀为可追踪任务
- 越南语团队的会议转录与音频识别（ASR）
- 自托管、不依赖付费 API 的团队工作流管理
- 跨 Slack/日历/Trello 同步单一规范任务避免重复工单

## 场景标签

`工作流自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L11: FOLLOWTHROUGH is an **open-source, MIT-licensed, Vietnamese-first** AI commitment & execution workspace. It turns n
> L19: - **100% Open-Source Self-Hostable AI Stack:** Run completely offline with **zero paid API keys** using `compose.os

## 星数曲线

```mermaid
xychart-beta
    title "gsthong/Followthrough 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `2f5b0c7425a0` · [字段定义](../../DATASET.md)*
