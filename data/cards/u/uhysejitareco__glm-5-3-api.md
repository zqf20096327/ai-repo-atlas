# uhysejitareco/glm-5-3-api

⭐ 50 · 推送 2026-12-26 · [GitHub](https://github.com/uhysejitareco/glm-5-3-api) · [官网](https://nano-gpt.com/r/jJTHbNpp) · 个人维护

**通过 NanoGPT 调用 GLM 5.3 模型的 API 使用文档与多语言示例**

面向需要在 NanoGPT 平台调用 GLM 5.3 模型的开发者，提供模型 ID（z-ai/glm-5.3）、OpenAI 兼容端点配置、token 定价表、上下文窗口说明（1M tokens，最大输出 131.1K），以及 Python、Node.js、TypeScript、Go 和 cURL 五种可直接运行的请求示例。仓库本身不包含模型或服务实现，内容为接入文档与示例代码，并包含 NanoGPT 新账户推荐折扣信息。运行示例需自行申请 NanoGPT API key 并设置环境变量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 OpenAI 兼容端点的 Base URL、模型 ID 与鉴权配置
- 列出输入/输出/缓存读取的每百万 token 定价
- 提供 Python、Node.js、TypeScript、Go、cURL 五种可运行示例
- 说明 1M 上下文、推理、工具调用、并行工具调用与结构化输出支持

## 适用场景

- 在 NanoGPT 上快速发起第一次 GLM 5.3 请求
- 复制现成代码片段集成到自己的应用中
- 评估调用该模型的 token 成本

## 场景标签

 · 领域:LLM 接入/文档教程

## 证据(README 行号)

> L1: # GLM 5.3 API
> L3: The **GLM 5.3 API** is available through the OpenAI-compatible endpoint on [NanoGPT][nanogpt]. Use `z-ai/glm-5.3` as
> L40: Set `NANOGPT_API_KEY` in your shell before running an example. Each sample sends the same text request to the model

## 星数曲线

```mermaid
xychart-beta
    title "uhysejitareco/glm-5-3-api 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-31"]
    y-axis "stars" 49 --> 51
    line [50, 50]
```

2026-12-27 50 → 2026-12-31 50（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1f881b26b8e3` · [字段定义](../../DATASET.md)*
