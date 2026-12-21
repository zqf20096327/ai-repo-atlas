# Shikigami-Lab/Shikigami-Protocol

⭐ 25 · Python · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/Shikigami-Lab/Shikigami-Protocol) · 组织维护 · 中文 README

**本地优先的 AI 桌面角色陪伴框架，带记忆与情绪状态机**

Electron/Vue + FastAPI 的桌面陪伴应用：角色卡定义初始人格，聊天中由模型抽取事实与共同经历形成记忆，情绪/精力/好感度状态跨会话延续；安静时后台反思并按沉默时长、冷却与每日上限主动发言；长期记忆可触发人格缓慢演化且可回滚。任务功能经 Docker 任务容器搜索、写文件、跑代码。无预编译安装包，需源码运行或 Docker 部署；模型可用云端 API 或本地端点。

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

- 记忆管线：事实抽取、ChromaDB 语义检索（可选）、每日日记与滚动摘要
- 情绪 × 精力 × 好感度状态机，影响后续回复语气与亲疏
- 后台反思与主动发言，支持 Focus 模式（body doubling）
- 人格演化：证据驱动的小幅修改、核心锚点、原文永不覆盖

## 适用场景

- 工作或学习时让角色安静陪伴并计时提醒
- 让角色记住长期目标和进度并定期跟进
- 让角色代办检索、整理文件与运行代码等任务

## 场景标签

`聊天机器人` `RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A local-first AI desktop companion for work, study and everyday life**
> L48: |**Right away**|Chat, memory, emotion, energy and affinity, persona evolution, group chat, `/todo`, `/timer` and `/
> L127: Chat, tool execution, reflection, memory extraction, vision and embeddings can each use their own model, so backgr

## 星数曲线

```mermaid
xychart-beta
    title "Shikigami-Lab/Shikigami-Protocol 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-21"]
    y-axis "stars" 18 --> 26
    line [19, 20, 22, 24, 25, 25]
```

2026-11-22 19 → 2026-12-21 25（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `54d70e12f356` · [字段定义](../../DATASET.md)*
