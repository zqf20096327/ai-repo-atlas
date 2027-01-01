# uhysejitareco/deepseek-v4-pro-0813-api

⭐ 51 · 推送 2026-12-26 · [GitHub](https://github.com/uhysejitareco/deepseek-v4-pro-0813-api) · [官网](https://nano-gpt.com/r/jJTHbNpp) · 个人维护

**在 NanoGPT 上调用 DeepSeek V4 Pro 0813 API 的接入示例集**

该仓库提供通过 NanoGPT 的 OpenAI 兼容端点调用 DeepSeek V4 Pro 0813 模型的接入资料：模型 ID、Base URL、认证方式、token 定价表、上下文窗口与最大输出说明，并附 Python、Node.js、TypeScript、Go 与 cURL 五种可直接运行的示例代码。面向需要调用该模型的开发者，属于 API 使用文档与示例集合，需自备 NanoGPT 账户与付费 API key，非模型本身的实现或托管方。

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

- 提供 OpenAI 兼容端点的 Base URL、模型 ID 与认证配置
- 列出 token 定价（输入 $1.30/输出 $2.60 每百万 token）与 1M 上下文说明
- 附 Python/Node.js/TypeScript/Go/cURL 五种语言的示例代码

## 适用场景

- 快速用 Python 或 Node.js 向 DeepSeek V4 Pro 发送 chat completions 请求
- 估算长上下文任务的 token 费用
- 为现有 OpenAI 兼容客户端切换到该模型取配置参数

## 场景标签

 · 领域:LLM API 接入文档/示例

## 证据(README 行号)

> L3: The **DeepSeek V4 Pro 0813 API** is available through the OpenAI-compatible endpoint on [NanoGPT][nanogpt]. Use `dee
> L40: Set `NANOGPT_API_KEY` in your shell before running an example. Each sample sends the same text request to the model

## 星数曲线

```mermaid
xychart-beta
    title "uhysejitareco/deepseek-v4-pro-0813-api 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 49 --> 52
    line [50, 51, 51]
```

2026-12-27 50 → 2027-01-01 51（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `99a20c0b4077` · [字段定义](../../DATASET.md)*
