# uhysejitareco/glm-5-3-abliterated-api

⭐ 53 · 推送 2026-12-26 · [GitHub](https://github.com/uhysejitareco/glm-5-3-abliterated-api) · [官网](https://nano-gpt.com/r/jJTHbNpp) · 个人维护

**面向开发者的 GLM 5.3 Abliterated 模型 API 调用示例与定价文档**

该仓库围绕通过 NanoGPT 的 OpenAI 兼容端点调用 `z-ai/glm-5.3-abliterated` 模型组织内容：列出模型 ID、每百万 token 的输入/输出/缓存读取价格、262.1K 上下文与 128K 最大输出，并提供 Python、Node.js、TypeScript、Go、cURL 五种可直接运行的示例代码与统一的 Base URL、鉴权方式说明。使用前提是注册 NanoGPT 账号并生成 API key、为余额充值后按量计费；仓库本身不含模型实现或服务端代码。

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

- OpenAI 兼容端点接入，模型 ID 为 z-ai/glm-5.3-abliterated
- 提供 Python/Node.js/TypeScript/Go/cURL 五种示例代码
- 列出输入 $0.429、输出 $1.45（每百万 token）的定价与缓存读取价
- 标注 262.1K token 上下文、128K 最大输出，支持推理与工具调用

## 适用场景

- 为应用接入 NanoGPT 上的 GLM 5.3 Abliterated 模型编写请求代码
- 估算该模型在不同 token 用量下的调用成本
- 测试长上下文与工具调用能力

## 场景标签

 · 领域:LLM API 接入/文档

## 证据(README 行号)

> L1: # GLM 5.3 Abliterated API
> L3: The **GLM 5.3 Abliterated API** is available through the OpenAI-compatible endpoint on [NanoGPT][nanogpt]. Use `z-ai
> L40: Set `NANOGPT_API_KEY` in your shell before running an example. Each sample sends the same text request to the model

## 星数曲线

```mermaid
xychart-beta
    title "uhysejitareco/glm-5-3-abliterated-api 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 51 --> 54
    line [52, 53, 53]
```

2026-12-27 52 → 2027-01-02 53（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `b5e2f6595c46` · [字段定义](../../DATASET.md)*
