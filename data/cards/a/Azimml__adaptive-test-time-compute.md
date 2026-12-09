# Azimml/adaptive-test-time-compute

⭐ 12 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/Azimml/adaptive-test-time-compute) · 个人维护

**面向 LLM 推理的自适应采样预算控制器**

基于答案一致性的 per-instance 推理计算分配控制器：从 2 个样本开始，每轮增量生成，通过三重停止门（最少 4 样本、多数计数≥3、多数比例≥0.7）与 8 样本预算上限决定何时停止采样。在 GSM8K 300 题上以 GPT-4.1-mini 评估，附完整实验结果、FastAPI 后端与 WebSocket 流式接口，另提供本地 Web 演示界面。运行实验需用户自备 OpenAI API key，预计算结果可离线查看。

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

- 三重停止准则（min_samples/min_agreement/confidence_threshold）防止过早停止
- 提供 HTTP/WebSocket API 与本地 Web 演示（单题、策略对比、批量实验）
- results/ 目录含 300 题完整实验输出，可用离线脚本查看
- config 参数（步长、阈值、预算上限）全部可配置并带校验

## 适用场景

- 研究 LLM 推理任务中按题难度动态分配采样预算
- 在固定预算基线（Fixed-1/4/8）之外对比自适应停止策略
- 离线复现已发布的 GSM8K 实验结果与停止点分布

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L7: A per-instance compute allocation controller for LLM reasoning that dynamically decides how many inference samples t
> L190: ## Research Context
> L192: Test-time compute scaling is an active 2025–2026 research direction. While partial solutions exist (heuristic earl

## 星数曲线

```mermaid
xychart-beta
    title "Azimml/adaptive-test-time-compute 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09"]
    y-axis "stars" 9 --> 13
    line [10, 12, 12]
```

2026-12-04 10 → 2026-12-09 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `fc4d5d8fe2bd` · [字段定义](../../DATASET.md)*
