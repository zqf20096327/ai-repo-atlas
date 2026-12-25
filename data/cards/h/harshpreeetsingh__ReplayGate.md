# harshpreeetsingh/ReplayGate

⭐ 4 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/harshpreeetsingh/ReplayGate) · [官网](https://replaygate-ai.kindly-snowboard.workers.dev/) · 个人维护

**在标注工单上对比 LLM 提示词、拦截发布前回归的评测工具**

针对带标注工单的提示词回归评测工具：用同一组标注样本运行基线与候选提示词或模型，按精确匹配判定 fixed/stable/missed/regressed，报告 per-class recall、macro recall、Wilson 95% 区间、p95 延迟，默认 90% 准确率门槛且任一回归即 HOLD 阻断发布；CI 中 `python main.py demo.json` 输出 JSON 并以退出码 1 表示 HOLD。附带 evidence CLI 检查检索与 agent 轨迹（top-3 recall、引用、步骤顺序）。本地推理经 Ollama，浏览器版用 Transformers.js 运行 MiniLM，另可自托管 Docker 镜像或部署 Cloudflare Worker。单用户本地 demo，建议仅 loopback。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 精确匹配判定 fixed/missed/regressed，任一回归即 HOLD 并以退出码 1 阻断 CI
- 报告 per-class recall、macro recall、Wilson 区间、p95 延迟与可选成本估算
- 双模型对比模式隔离模型变更（Qwen 0.5B vs 7B 示例）
- evidence CLI 评估检索与工具调用轨迹，检测编造引用与步骤错序

## 适用场景

- 发布新提示词前在标注工单上验证无回归
- 在 CI 中自动门禁 LLM 分类与检索变更
- 本地对比两个 Ollama 模型在同一 prompt 下的表现差异

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: Compare two sets of label descriptions. Inspect per-class recall and macro recall over represented classes, flag can
> L46: Run `python evidence.py evidence.json` on saved baseline and candidate traces. Exit 1 blocks a change when a metric
> L77: Use `python main.py demo.json` in CI with a running Ollama server. It prints JSON and exits 1 on HOLD. Treat execut

## 星数曲线

```mermaid
xychart-beta
    title "harshpreeetsingh/ReplayGate 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-24 4 → 2026-12-25 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `15dd4708dcae` · [字段定义](../../DATASET.md)*
