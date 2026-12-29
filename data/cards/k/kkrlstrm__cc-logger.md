# kkrlstrm/cc-logger

⭐ 13 · Python · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/kkrlstrm/cc-logger) · [官网](https://kaikarlstrom.com/platform) · 个人维护

**记录 Claude Code 会话与工具调用到 Postgres 的可观测性工具**

基于 Claude Code HTTP hooks 的记录层：将每次会话、子代理调用、工具调用及中间叙述写入 Postgres（五张表，JSONB 存载荷），提供 sessions/inspect/insights/rate 等 CLI 与 17 个现成 SQL 查询，支持跨会话一致性比对与漂移检测、token 与模型用量统计、默认密钥脱敏。Docker Compose 或 uv 本地运行，可经 launchd/systemd 自启。现为 callusguard 五阶段循环中的 record 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 捕获会话、子代理、工具调用及工具间文本叙述（>50KB 载荷分表存储）
- 跨运行一致性比对：工具序列漂移、双会话 diff、分支点定位查询
- 从转录恢复实际运行模型与 token 用量，hook 流本身不提供
- 默认正则脱敏 API key/bearer token/连接串密码，可 REDACT_SECRETS=0 关闭

## 适用场景

- 回看自己 Claude Code 会话的真实执行路径与失败点
- 团队在多客户/多项目运行同一 agent 时检查是否偏离标准路径
- 基于记录把重复出现的失败模式转化为运行时护栏

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L1: # cc-logger
> L10: **Agent QA infrastructure for Claude Code workflows.** Replay, inspect, and compare agent runs so repeated workflow
> L36: Built on Claude Code's HTTP hooks — no patches or modifications to Claude Code itself.

## 星数曲线

```mermaid
xychart-beta
    title "kkrlstrm/cc-logger 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-11-30 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8081d2f71830` · [字段定义](../../DATASET.md)*
