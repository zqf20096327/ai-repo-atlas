# Metaculus/forecasting-tools

⭐ 96 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Metaculus/forecasting-tools) · 组织维护

**面向 Metaculus 用户的 AI 预测机器人构建框架与预测工具库**

基于 Python 与 Streamlit 的预测与研究工具包，核心是与 Metaculus FutureEval 锦标赛对接的 Forecasting Bot（内置 MainBot 与 TemplateBot 两个预制机器人，可继承类并覆写预测/研究方法来定制），并附带 Metaculus API 封装、基于 litellm 的统一 LLM 接口（重试、结构化输出、费用追踪）、MonetaryCostManager 费用上限管理与 Exa/Perplexity 网页搜索支持。机器人流程为研究问题、生成多个独立预测、聚合为最终预测并保存推理记录。安装即 pip，部分功能需额外 extras。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 MainBot/TemplateBot 两个预制预测机器人，可继承定制而不重写聚合与 API 代码
- MetaculusClient 封装官方 API，支持二值、多选、数值、日期类问题的读取与提交
- GeneralLlm 统一接口（基于 litellm）：重试逻辑、结构化输出验证、代码执行
- MonetaryCostManager 对 AI/API 开销设置上限并追踪用量

## 适用场景

- 参加 Metaculus FutureEval 机器人预测锦标赛
- 对自定义问题生成概率预测并获得推理过程记录
- 统一接口调用多家 LLM 并追踪 API 成本

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L18: - 🎯 **Forecasting Bot:** General forecaster that integrates with the Metaculus FutureEval bot tournament and provid
> L79: The bot will:
> L82: 3. Combine these predictions into a final forecast

## 星数曲线

```mermaid
xychart-beta
    title "Metaculus/forecasting-tools 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-12", "2026-12-21", "2026-12-25", "2026-12-28", "2026-12-29"]
    y-axis "stars" 90 --> 97
    line [91, 92, 93, 94, 95, 96, 96]
```

2026-11-30 91 → 2026-12-29 96（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `0d9d9092c6e0` · [字段定义](../../DATASET.md)*
