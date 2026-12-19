# Roriz/active_genie

⭐ 166 · Ruby · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/Roriz/active_genie) · [官网](https://activegenie.ai/) · 个人维护

**Ruby 开发者的 GenAI 功能工具库：比较、评分、排序**

面向 Ruby 开发者的 GenAI 功能构建工具包，模块与模型无关、跨提供商可用。提供 Comparator（结构化辩论式主观比较）、Scorer（领域专家陪审团评分）、Ranker（锦标赛排序）与 Lister 等模块，每个模块返回含 data/reasoning/metadata 的统一 Result。通过自定义基准测试每次版本与模型更新、推理式提示与专用提示保持结果一致性。以 Ruby gem 分发，需 Ruby ≥ 3.4.0 与任一支持的 API key 或本地服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Comparator/Scorer/Ranker/Lister 四类模块返回统一 Result 结构
- 自带基准测试流程，按版本与模型更新测量一致性
- 支持 13+ 云提供商及 Ollama/llama.cpp/LM Studio/vLLM 本地服务器
- 提供 rake 任务为自有 LLM 功能运行 golden-set 评测

## 适用场景

- 在 Ruby 应用中给文本按自定义标准打分或排序
- 对两个候选输入做主观优劣判定
- 对大批量条目按标准排序并取得最优项

## 场景标签

 · 领域:LLM 基础设施/应用开发工具

## 证据(README 行号)

> L6: **ActiveGenie** is a toolkit for building GenAI features in Ruby. Its modules are model-agnostic and work across pro
> L17: - An API key or cloud credentials for any supported provider (OpenAI, Anthropic, DeepSeek, Google, OpenRouter, Azur

## 星数曲线

```mermaid
xychart-beta
    title "Roriz/active_genie 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-30", "2026-12-18", "2026-12-19"]
    y-axis "stars" 165 --> 168
    line [166, 167, 166, 166]
```

2026-11-20 166 → 2026-12-19 166（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `217c9a1b6175` · [字段定义](../../DATASET.md)*
