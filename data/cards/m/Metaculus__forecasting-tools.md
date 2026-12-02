# Metaculus/forecasting-tools

⭐ 91 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/Metaculus/forecasting-tools) · 组织维护

**为 Metaculus 构建预测 Bot 并辅助人类做预测的 Python 框架**

Python + Streamlit 构建的预测与研究工具集：提供可直接接入 Metaculus FutureEval 锦标赛的预测 Bot（内置 MainBot 与 TemplateBot，可继承自定义研究/预测方法而无需重写聚合与 API 代码）、Metaculus API 封装（读取/发布问题与锦标赛）、基于 litellm 的通用 LLM 封装（重试、结构化输出、代码执行、成本追踪）及费用上限管理。用户需自行配置环境变量（Metaculus token 及可选的搜索 API key），包仍处于实验阶段，API 不保证完全稳定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 MainBot/TemplateBot 两个预测 Bot，可继承 TemplateBot 自定义
- MetaculusClient 封装 Metaculus API，支持多类型问题与锦标赛
- 基于 litellm 的 GeneralLlm 提供重试、结构化输出与成本追踪
- MonetaryCostManager 按 max_cost 上限追踪 AI/API 开销

## 适用场景

- 让 Bot 代表我参加 Metaculus FutureEval 预测锦标赛
- 对难回答的现实问题批量生成概率预测并保存推理记录
- 统一封装多家 LLM 并控制 API 花费预算

## 场景标签

`模型网关` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L18: - 🎯 **Forecasting Bot:** General forecaster that integrates with the Metaculus FutureEval bot tournament and provid
> L23: - **General LLM Wrapper:** A unified interface around litellm with retry logic, the Metaculus proxy, structured out

## 星数曲线

```mermaid
xychart-beta
    title "Metaculus/forecasting-tools 星数(近 7 点)"
    x-axis ["2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-18", "2026-12-02"]
    y-axis "stars" 86 --> 92
    line [87, 88, 87, 89, 90, 91, 91]
```

2026-10-30 87 → 2026-12-02 91（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `c5d4170b4848` · [字段定义](../../DATASET.md)*
