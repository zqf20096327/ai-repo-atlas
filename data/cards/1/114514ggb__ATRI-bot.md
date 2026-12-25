# 114514ggb/ATRI-bot

⭐ 69 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/114514ggb/ATRI-bot) · [官网](https://xn--jlq249bliy.top/) · 个人维护 · 中文 README

**聚焦群聊场景的 QQ 机器人：LLM 对话、记忆与工具执行**



## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 完整 LLM 聊天链路：流式逐步分发、Function Calling/MCP 工具编排、21 个内置工具
- 两级记忆系统：短期摘要压缩 + pgvector/pgroonga 双路 RRF 融合长期召回
- Docker/本机/E2B 三种沙盒后端与异步后台 Shell 任务
- OneBot v11 与 QQ 官方机器人 API v2 多平台接入，附 Web 管理面板

## 适用场景

- 为 QQ 群部署一个接入 LLM 的群聊机器人
- 学习如何从零搭建 LLM Agent Bot 的工程实践
- 需要一个带长期记忆和代码沙盒的对话机器人框架

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L35: - **完整的 LLM 聊天与轮次调度全链路**：从提示词构建、流式生成逐步 Action 分发、Function Calling / MCP 工具编排，到同会话**轮次软抢占与增量上下文无损继承**
> L47: 一个支持 **OneBot v11**（推荐 LuckyLillia / SnowLuma）与 **QQ 官方机器人 API v2（`qqbot`）** 多平台接入的 QQ Bot，以群聊场景为核心深度定制，同时完整支持私聊对话。

## 星数曲线

```mermaid
xychart-beta
    title "114514ggb/ATRI-bot 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-06", "2026-12-25"]
    y-axis "stars" 68 --> 71
    line [70, 69, 69]
```

2026-11-26 70 → 2026-12-25 69（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `05e0f2edc58c` · [字段定义](../../DATASET.md)*
