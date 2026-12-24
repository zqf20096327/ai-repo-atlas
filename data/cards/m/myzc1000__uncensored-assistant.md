# myzc1000/uncensored-assistant

⭐ 50 · 推送 2026-12-21 · [GitHub](https://github.com/myzc1000/uncensored-assistant) · 个人维护

**面向用户的去审查化模型 API 托管服务**

Abitmodels 是一个去审查（abliterated）语言模型的托管服务：提供移除内置拒绝行为的开放权重模型，通过 OpenAI 兼容的聊天补全 API 交付。支持 LLaMA、Mistral 等模型家族的多种规格，并提供 GGUF 量化版本用于本地推理。模型行为因家族和量化程度而异，当前模型目录、定价与速率限制需查看官网。README 未给出安装命令，服务以在线 API 形式提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供移除拒绝行为的 abliterated 模型权重
- OpenAI 兼容的聊天补全 API，可直接对接现有客户端
- 提供 GGUF 量化版本用于本地推理
- 多种模型规模可选

## 适用场景

- 通过 API 调用无拒绝过滤的文本生成服务
- 下载量化权重在本地运行去审查模型
- 接入现有 OpenAI 风格客户端而无需修改代码

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9: Abitmodels is a hub for abliterated language models: open-weight models that have had
> L11: declining or hedging. The models are served through a simple, OpenAI-compatible API.
> L17: - Drop-in chat completion API, compatible with existing OpenAI-style clients

## 星数曲线

```mermaid
xychart-beta
    title "myzc1000/uncensored-assistant 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 14 --> 53
    line [17, 28, 50]
```

2026-12-21 17 → 2026-12-24 50（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `791453ae29d0` · [字段定义](../../DATASET.md)*
