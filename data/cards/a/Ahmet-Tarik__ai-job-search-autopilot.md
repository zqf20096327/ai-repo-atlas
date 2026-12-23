# Ahmet-Tarik/ai-job-search-autopilot

⭐ 3 · Python · MIT · 推送 2026-11-09 · [GitHub](https://github.com/Ahmet-Tarik/ai-job-search-autopilot) · 个人维护

**人机协同求职自动化：本地模型初筛+Claude 排序+Telegram 审批**

基于 ai-job-search 框架构建的求职自动流水线，每日定时发现职位（LinkedIn/freehire/Lever/Greenhouse），用本地 Qwen（经 Ollama）按确定性规则初筛，且每次模型给出的拒绝理由须引用可验证的原文；Claude 负责排序与起草 LaTeX 简历/求职信，Telegram 下发冻结编号的候选名单，提交必须经聊天内显式审批。限 macOS launchd 调度，依赖 Python 3.10+、Claude Desktop 定时任务；无自动外发，Gmail/日历只读。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- LLM 输出按不可信处理：JSON schema 校验+引文逐条对照职位原文验证
- 两个本地模型在 47 条标注职位上实测对比后选型，结果与回退路径写入 docs/benchmarks.md
- 每 3 次本地拒绝抽 1 条送 Claude 审计，14 天漏选 2 条合格职位自动关停本地初筛
- 冻结短名单编号+申请包状态机，提交仅限显式审批命名后

## 适用场景

- 每天自动筛掉不符条件的初级职位，只看人工审批后的短名单
- 让 Claude 基于已验证的个人资料起草定制简历和求职信
- 保持简历与求职信事实只来自个人资料，防止编造技能

## 场景标签

`工作流自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L5: A human-in-the-loop job-search automation that runs every day on a Mac: it discovers new software jobs,
> L16: **Tech stack:** Python 3 (stdlib + Pydantic) · Ollama with Qwen 3.5 9B · Claude (Claude Desktop scheduled tasks,
> L131: - **No automatic submission or outbound messages.** Telegram replies authorize preparation only.

## 星数曲线

```mermaid
xychart-beta
    title "Ahmet-Tarik/ai-job-search-autopilot 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `558f6e29f508` · [字段定义](../../DATASET.md)*
