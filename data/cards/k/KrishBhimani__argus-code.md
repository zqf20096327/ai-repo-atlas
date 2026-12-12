# KrishBhimani/argus-code

⭐ 10 · Python · MIT · 推送 2026-11-16 · [GitHub](https://github.com/KrishBhimani/argus-code) · [官网](https://krishbhimani.github.io/argus/) · 个人维护

**本地化查看 Claude Code 与 Codex 会话开销与工具调用的可观测性控制台**

Argus 持续读取 Claude Code 与 OpenAI Codex 写入磁盘的会话转录文件，将其解析为会话/回合行并存入本机 SQLite，按公开价格表为每个回合计价，并在 localhost:4242 提供仪表盘：会话网格、逐回合形态、子代理时间线、趋势与工具错误率。每 10 分钟运行检测器生成错误率/花费/缓存命中告警；全文检索为可选功能。仅需 Python ≥ 3.11 与已有的 agent 目录，数据不出本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐回合成本计价与 duration×tokens 散点等会话分析视图
- 子代理 X-ray：记录任务指令、工具、花费与时间线
- 三类检测器（错误率激增/花费激增/缓存命中率下降）每 10 分钟生成告警
- 仅绑定 127.0.0.1，无遥测与 LLM 调用，全文检索需显式开启

## 适用场景

- 查看我用 Claude Code / Codex 的 token 与费用花在了哪个回合
- 排查某个工具何时开始频繁报错
- 永久保留会话历史，避免 Claude Code 30 天日志轮转丢失记录

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5:  The observability console for Claude Code and Codex — local-first, permanent, and honest about cost.
> L22: they spawned — and then tell you almost nothing about it. Argus tails those files into
> L24: `http://localhost:4242` that answers the questions the transcripts never do: *what am I

## 星数曲线

```mermaid
xychart-beta
    title "KrishBhimani/argus-code 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-05 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `73de778cd2c4` · [字段定义](../../DATASET.md)*
