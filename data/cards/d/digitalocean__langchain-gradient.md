# digitalocean/langchain-gradient

⭐ 15 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/digitalocean/langchain-gradient) · [官网](https://pypi.org/project/langchain-gradient/) · 组织维护

**接入 DigitalOcean Gradient 推理服务的 LangChain 集成包**

LangChain 与 DigitalOcean Gradient Serverless Inference 的集成包，以 ChatGradient 聊天模型类接入 Gradient 托管的模型（如 llama3.3-70b-instruct），支持调用与流式输出。凭据通过 DIGITALOCEAN_INFERENCE_KEY 环境变量配置，密钥在 DigitalOcean 云控制台的 Serverless Inference 页面创建。1.0.0 起以 pydo 替代已弃用的 gradient SDK，要求 Python 3.11+。面向使用 LangChain 并需要调用 Gradient 托管模型的开发者。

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

- 提供 ChatGradient 聊天模型类，支持 invoke 与 stream 流式输出
- 通过 DIGITALOCEAN_INFERENCE_KEY 环境变量配置凭据
- 1.0.0 迁移到 pydo SDK，gradient SDK 将于 2026-08-15 退役
- 要求 Python 3.11+，超时参数默认 120 秒

## 适用场景

- 在 LangChain 应用中调用 DigitalOcean Gradient 上的模型
- 用流式输出逐块返回聊天结果
- 将现有 gradient SDK 项目迁移到 pydo

## 场景标签

 · 领域:LLM 基础设施/推理接入

## 证据(README 行号)

> L4: This package contains the LangChain integration with DigitalOcean Gradient Serverless Inference.
> L36: ```python
> L43: llm = ChatGradient(

## 星数曲线

```mermaid
xychart-beta
    title "digitalocean/langchain-gradient 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-22", "2027-01-01"]
    y-axis "stars" 14 --> 17
    line [16, 15, 15]
```

2026-12-02 16 → 2027-01-01 15（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `1b7de2c34f80` · [字段定义](../../DATASET.md)*
