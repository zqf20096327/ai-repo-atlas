# uhysejitareco/claude-opus-5-6-api

⭐ 52 · 推送 2026-12-26 · [GitHub](https://github.com/uhysejitareco/claude-opus-5-6-api) · [官网](https://nano-gpt.com/r/jJTHbNpp) · 个人维护

**面向开发者的 Claude Opus 5.6 API 接入示例集（经 NanoGPT）**

该仓库提供通过 NanoGPT 的 OpenAI 兼容端点调用 anthropic/claude-opus-5.6 模型的接入文档：给出 Base URL、模型 ID、Bearer 认证方式、按百万 token 计价的费率表，以及 1M token 上下文与 128K 最大输出等目录标注信息。仓库内含 Python、Node.js、TypeScript、Go、cURL 五种可直接运行的示例脚本，均发送同一段文本请求并从 choices[0].message.content 读取结果。使用前需在 NanoGPT 注册并生成 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 Python/Node.js/TypeScript/Go/cURL 五种语言的请求示例
- 给出 OpenAI 兼容端点的 Base URL、模型 ID 与 Bearer 认证配置
- 列出输入/输出/缓存读取的 token 费率与费用估算示例

## 适用场景

- 第一次通过 OpenAI 兼容接口接入 claude-opus-5.6
- 查询该模型在 NanoGPT 上的定价与上下文限制
- 复制现成的多语言请求代码发起首次调用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: The **Claude Opus 5.6 API** is available through the OpenAI-compatible endpoint on [NanoGPT][nanogpt]. Use `anthropi
> L21: ## How to get an API key and call the model
> L38: ## API code examples

## 星数曲线

```mermaid
xychart-beta
    title "uhysejitareco/claude-opus-5-6-api 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-30"]
    y-axis "stars" 51 --> 53
    line [52, 52]
```

2026-12-27 52 → 2026-12-30 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `fbd7481c7563` · [字段定义](../../DATASET.md)*
