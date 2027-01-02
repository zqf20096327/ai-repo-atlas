# Entelligence-AI/agentplay

⭐ 385 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Entelligence-AI/agentplay) · [官网](https://entelligence.ai/agentplay) · 组织维护

**把编码 agent 会话回放为地图与时间线的本地查看工具**

读取本机多个编码 agent（Claude Code、Codex、Cursor 等 11 种）留下的会话日志，构建去隐私的回放地图与时间线，并在本地浏览器查看器中播放：展示文件读写、工具调用、错误、重试、子 agent、token 与成本等轨道。仅依赖 Python 3.11+ 标准库，无需账号与 API key，会话数据不离开本机，唯一网络调用为可选的邮箱订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 11 种编码 agent 会话日志解析，位置可覆盖
- radial 地图与可变速回放时间线，含错误分组与任务切分
- 无运行时依赖，数据不出本机，可设环境变量禁网
- 每个视图为 URL，可在相同数据上分享定位

## 适用场景

- 排查编码 agent 是否陷入命令重试循环
- 回看 agent 编辑文件前读过哪些上下文
- 按模型或子 agent 过滤分析会话成本与错误

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L10: **See what your coding agent actually did. Replay every session as a map and a timeline: what it read, what it edit
> L28: Your agent's transcripts already record what it did: which files it read before editing, which commands it retried,
> L30: agentplay makes that data readable. Every session becomes a map of everything it touched and a timeline you can pla

## 星数曲线

```mermaid
xychart-beta
    title "Entelligence-AI/agentplay 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 378 --> 386
    line [380, 379, 380, 381, 382, 383, 384, 385, 384, 385, 385]
```

2026-12-04 380 → 2027-01-02 385（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `cab0064ee871` · [字段定义](../../DATASET.md)*
