# ahmadmustafa02/CodePulse

⭐ 41 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/ahmadmustafa02/CodePulse) · [官网](https://getcodepulse.vercel.app/) · 个人维护

**AI 审查 GitHub PR 并给出逐行评论与分析看板的应用**

面向 GitHub 仓库的自动化代码审查系统：以 GitHub App 形式接入，webhook 触发后经 HMAC 验证入队 BullMQ/Redis，worker 拉取 diff，先经注入防御门（嵌入+逻辑回归分类器，allow/flag/block），再由 Groq 两阶段结构化分析生成精确到行的评论（含类别、严重级、建议），结果落库供看板统计与每周邮件摘要。支持多租户隔离、幂等去重、任务重试与全链路 Trace；自带标注基准数据集用于评估审查模型精确率/召回率。部署依赖 Redis、Postgres（Neon）与 Vercel/Azure。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GitHub App webhook 触发的异步审查流水线（BullMQ/Redis + 独立 worker）
- 模型运行前的 prompt 注入防御门（allow/flag/block）
- 精确到行的评论，含类别、严重级与修复建议
- 带标注 diff 基准数据集与对抗性注入评估 harness

## 适用场景

- 为团队仓库自动审查每个 PR 并留逐行评论
- 查看开发者与仓库的缺陷类别和文件热点统计
- 评估不同 LLM 在代码审查任务上的精确率/召回率

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L17: **CodePulse** is an end-to-end AI code-review system for GitHub pull requests. It verifies webhooks, enqueues durab
> L31: |Structured LLM analysis|Two-pass triage + chunked review via `GroqAnalysisService.analyzeDiff()`|
> L171: Offline benchmark under `server/eval/` (dataset + runner). Production analysis model: **`openai/gpt-oss-20b`**. Co

## 星数曲线

```mermaid
xychart-beta
    title "ahmadmustafa02/CodePulse 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 17 --> 43
    line [19, 41, 41]
```

2026-12-28 19 → 2027-01-01 41（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `adb80b2acd8d` · [字段定义](../../DATASET.md)*
