# review-bench/ReviewBench

⭐ 128 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/review-bench/ReviewBench) · [官网](https://review-bench.ai) · 组织维护

**评估 AI 代码审查系统的可复现基准（219 个真实 PR）**

GitHub 开发的代码审查系统基准：提供经人工审核的 golden findings 集作为标准答案，将 agent 的审查发现与参照集对比，衡量识别有效问题的可靠性并统计误报；结果可按严重度与类别维度查看。语料含 25 个测试任务与 219 个完整任务，来自 25/187 个仓库并配有镜像仓库以保证可复现；提供本地评审脚本、judging CLI、Codex CLI 示例适配器与自服务提交流程，榜单结果须通过官方 portal 提交。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 25 个测试任务与 219 个完整任务，附带人工审核的 golden findings
- 每个源仓库配有镜像，上游被删仍可复现运行
- 提供 judging CLI，可自选 LLM judge 私下评分调优
- 通过自服务门户提交评审 agent，凭据经 Azure Key Vault 注入容器

## 适用场景

- 在本地对自家代码审查 agent 做离线基准测试与调优
- 将代码审查产品提交到公开排行榜获得官方评分
- 按严重度和类别分析审查 agent 的误报情况

## 场景标签

`代码审查` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L4: ReviewBench, developed by GitHub, is an open, reproducible benchmark for evaluating AI code review systems on real-w
> L6: For each pull request, the benchmark provides a human-reviewed golden set of code review findings that serves as the
> L34:  Privately score findings for tuning with an LLM judge you choose.

## 星数曲线

```mermaid
xychart-beta
    title "review-bench/ReviewBench 星数(近 20 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 98 --> 130
    line [100, 102, 106, 108, 111, 112, 114, 116, 118, 119, 120, 122, 123, 124, 125, 126, 125, 127, 128, 128]
```

2026-11-12 100 → 2026-12-11 128（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `d0575add9a10` · [字段定义](../../DATASET.md)*
