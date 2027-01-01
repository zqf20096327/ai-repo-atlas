# OpenPipe/OpenPipe

⭐ 2,841 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/OpenPipe/OpenPipe) · [官网](https://openpipe.ai) · 组织维护

**面向开发者的 LLM 微调与模型托管平台**

开源的微调与模型托管平台：用高成本 LLM 的请求日志微调更小更便宜的模型，支持查询历史请求、内置过滤器、数据集剪枝去重，以及在基准模型与微调模型之间评测对比。通过 Python/TypeScript SDK 接入，提供 OpenAI 兼容的 chat completions 端点，切换模型只需改模型名；微调后的模型可托管在平台或下载权重。本地运行需 PostgreSQL、NodeJS 20 与 GitHub OAuth 配置。README 声明开源版开发已暂停，计划以 open core 模式重新开放非专有部分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 OpenAI 兼容的 chat completions 端点与 Python/TypeScript SDK
- 支持微调 Mistral、Llama 3、GPT-3.5 等基础模型，可托管或下载权重
- 内置请求日志查询过滤器与数据集剪枝（去除重复系统提示等）
- 一行代码在 OpenAI 模型与微调模型之间切换

## 适用场景

- 把现有 OpenAI 请求日志转化为微调数据集
- 为特定任务训练更小成本的替代模型
- 对比微调模型与基准模型的输出准确率

## 场景标签

`微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9:  Open-source fine-tuning and model-hosting platform.
> L19: Use powerful but expensive LLMs to fine-tune smaller and cheaper models suited to your exact needs. Query your past

## 星数曲线

```mermaid
xychart-beta
    title "OpenPipe/OpenPipe 星数(近 4 点)"
    x-axis ["2026-12-17", "2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2838 --> 2842
    line [2839, 2840, 2841, 2841]
```

2026-12-17 2,839 → 2027-01-01 2,841（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e675f30609bf` · [字段定义](../../DATASET.md)*
