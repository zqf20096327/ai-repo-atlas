# ChrisChen667788/Your-First-LLM-Studio

⭐ 79 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ChrisChen667788/Your-First-LLM-Studio) · [官网](https://github.com/ChrisChen667788/Your-First-LLM-Studio/blob/main/docs/README.md) · 个人维护 · 中文 README

**用自己的任务比较本地 LLM 并复测旧失败案例**

面向本地模型使用者的评测工作台：对同一组任务运行两个模型、量化版本或 LoRA 适配器，逐条检查答案与等待时间，输出是否建议切换、保留或补充证据的判定。支持导入已有回答与聊天导出离线核对、保存失败案例并在新模型到来时复测、分离熟悉/新见/公开任务、统计正确且按时完成的比例与延迟分布。以源码形式分发，本地检查覆盖构建与 99 条路由，示例无需模型权重或 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 在同一任务集上对比两个模型/量化/LoRA 配置并给出切换建议
- 保存失败案例并在新候选模型上自动复测
- 支持导入已有回答离线核对，无需重新推理
- 附带负载与延迟窗口测试（并发、首字延迟、按时正确率）

## 适用场景

- 换新模型前验证它是否修复了我保存的失败案例
- 比较量化版本和 LoRA 适配器在我业务任务上的表现
- 测试本地机器在不同并发下的吞吐与延迟

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Should you switch local models?** Compare two models, quantizations or LoRA adapters on your own tasks. Inspect th
> L38: 2. **Run your own comparison.** Open Evaluate an upgrade, connect your local server, and pick two configurations. U

## 星数曲线

```mermaid
xychart-beta
    title "ChrisChen667788/Your-First-LLM-Studio 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-16", "2027-01-02"]
    y-axis "stars" 78 --> 83
    line [82, 81, 79, 79]
```

2026-12-03 82 → 2027-01-02 79（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `336072746ce1` · [字段定义](../../DATASET.md)*
