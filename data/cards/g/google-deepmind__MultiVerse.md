# google-deepmind/MultiVerse

⭐ 54 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/google-deepmind/MultiVerse) · [官网](https://multiverse-benchmark.com) · 组织维护

**DeepMind 的工具调用 Agent 真实任务委派评测基准**

Google DeepMind 发布的工具使用基准，模拟 Gmail、Slack、WhatsApp、Instagram、Spotify 等 35 个真实服务，包含 800 余个工具，运行在自包含沙箱中。任务分单轮/多轮（带用户模拟器）、有无行为引导指令四种设置；Agent 与去品牌化 API 交互，评估器检查最终状态、回复与指令遵循。支持裸 harness 与 OpenCode、OpenClaw、OpenHands、Hermes 四种终端 harness；任务数据托管在 Hugging Face，评估在 Docker 内运行，结果查看器与排行榜随附。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 35 个模拟服务、>800 个工具的自包含沙箱环境
- 四种任务设置：单/多轮 × 有/无行为引导
- 支持裸 harness 与 OpenCode/OpenClaw/OpenHands/Hermes 四种 harness
- 状态+回复+指令遵循的验证器评估，附结果查看器与排行榜

## 适用场景

- 评测自研或开源模型在多轮工具调用任务上的表现
- 对比不同 agent harness 在同一基准上的结果
- 向官方排行榜提交评估结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L50: MultiVerse is a trustworthy tool-use benchmark from Google DeepMind for
> L59: MultiVerse evaluates tool-using agents in simulated application environments.
> L64: calls), and four end-user harnesses (OpenCode, OpenClaw, OpenHands, and

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/MultiVerse 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-15", "2026-12-19", "2026-12-21", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 30 --> 56
    line [32, 46, 47, 48, 49, 50, 51, 52, 53, 54]
```

2026-12-03 32 → 2027-01-01 54（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `d37a68fbfb03` · [字段定义](../../DATASET.md)*
