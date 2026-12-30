# Endgame-Labs/understudy

⭐ 20 · Rust · MIT · 推送 2026-12-01 · [GitHub](https://github.com/Endgame-Labs/understudy) · 组织维护

**CPU 本地代理：为重复性窄问题训练小模型以替代上游决策模型调用**

针对 System One 决策模型（TypeSafe Jev、Fireworks Rune、Cloudflare Clef）与 OpenAI Decisions API 的 HTTP 代理，以 drop-in 方式部署。对管道、ETL、agent 循环中反复出现的同一窄问题，先转发给上游 lead 模型并训练小型 CPU 模型（understudents），当与 lead 达到统计一致（95% Wilson 下界、0.90 目标）后本地作答；约 1/10 本地答案经后台审计，不合格自动降级回 lead。支持 shadow/serve/race/forward 四种模式、快照持久化、多租户隔离，并提供 Prometheus 指标。仅适用于窄而重复的文本判断，不支持图像与宽泛问题。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按问题训练小型 CPU 模型，达到统计一致后本地作答（p50 0.07-0.24 ms）
- shadow/serve/race/forward 四种运行模式与后台审计自动降级机制
- 11 种 understudent 设计自动竞赛（含 EmbeddingGemma 2 向量）
- 崩溃安全快照与多租户隔离（--tenant-header）

## 适用场景

- ETL/agent 循环中数百万次重复的窄问题分类降本与降延迟
- lead 模型限流或宕机时保持本地持续服务
- shadow 模式先行验证再切换生产流量

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Understudy is a drop-in, CPU-only HTTP proxy for System One decision models (such as TypeSafe Jev, Fireworks Rune, a
> L62: - **System One** (`POST /v1/systemone`): TypeSafe Jev (`export TYPESAFE_BASE_URL=http://127.0.0.1:8787`), Fireworks

## 星数曲线

```mermaid
xychart-beta
    title "Endgame-Labs/understudy 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-28", "2026-12-30"]
    y-axis "stars" 7 --> 21
    line [8, 9, 10, 12, 19, 20, 20]
```

2026-12-01 8 → 2026-12-30 20（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e4caafc5f363` · [字段定义](../../DATASET.md)*
