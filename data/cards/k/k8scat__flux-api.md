# k8scat/flux-api

⭐ 24 · Go · MIT · 推送 2026-12-13 · [GitHub](https://github.com/k8scat/flux-api) · [官网](https://openai-all.com) · 个人维护 · 中文 README

**面向开发者的 Flux 文生图 OpenAI 兼容 API 服务**

将 SiliconFlow 和 Getimg.AI 的免费 Flux 文生图渠道封装为兼容 OpenAI Image（/v1/images/generations）与 Chat（/v1/chat/completions）接口的 API 服务，支持开启自动翻译 Prompt（面向中文输入），可直接接入 one-api / one-hub / new-api 等中转平台。通过 Docker 部署，模型与鉴权凭据由环境变量配置（SiliconFlow 使用 API Key，GetimgAI 使用登录 Cookie）。README 未给出非 Docker 的运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 OpenAI 的 Image 与 Chat 两类接口生成图片
- 支持开启自动翻译 Prompt（针对 Flux 中文理解场景）
- 提供 SiliconFlow 限时免费与 Getimg.AI 每月 100 次免费渠道
- 可直接接入 one-api / one-hub / new-api 中转平台

## 适用场景

- 用 OpenAI 客户端格式调用 Flux 文生图
- 将免费文生图渠道汇入 one-api 等中转平台统一管理
- 中文 Prompt 自动翻译后生成图片

## 场景标签

`图像生成` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **免费渠道的 Flux 文生图 API，同时兼容 OpenAI 的 Image 和 Chat 接口，支持自动翻译 Prompt，可以直接接入 one-api / one-hub / new-api 等中转平台**
> L31: ### 兼容 Image 接口
> L43: curl http://127.0.0.1:8080/v1/chat/completions \

## 星数曲线

```mermaid
xychart-beta
    title "k8scat/flux-api 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-12-25 24 → 2026-12-26 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1e04d454c7c5` · [字段定义](../../DATASET.md)*
