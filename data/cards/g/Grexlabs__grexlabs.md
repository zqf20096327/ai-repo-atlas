# Grexlabs/grexlabs

⭐ 3 · MIT · 推送 2026-11-25 · [GitHub](https://github.com/Grexlabs/grexlabs) · [官网](https://www.grexlabs.in) · 组织维护 · 中文 README

**开发者免钥调用 314+ 模型的 OpenAI 兼容免费 API 平台**

GrexLabs 提供一个 OpenAI 兼容端点，聚合来自 25+ 上游供应商的 314+ 大语言模型，并同时兼容 Anthropic 与 Gemini 两种 API 格式。免费层（`:free` 后缀模型，31 个 ID + `auto:free`）无需密钥、无需注册即可无限调用；其余旗舰模型需 `sk-gl-` 付费密钥。附带免钥 Web 搜索 API（Bing→DuckDuckGo→Google→Wikipedia 链，默认 region=IN）与免费文本生成图/图生图 API。流式响应含 15 秒心跳、60 秒停顿看门狗与多供应商自动故障转移机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一端点聚合 314+ 模型，兼容 OpenAI / Anthropic / Gemini 三种 API 格式
- 免费层零密钥、零注册调用，`auto:free` 自动选择最佳免费模型
- SSE 流式含 15s 心跳、60s 停顿看门狗、保证 `data: [DONE]` 终止符
- 免费 Web 搜索 API 与免费 t2i+i2i 图像生成 API，含多供应商故障转移

## 适用场景

- 为零代码成本的应用接入多种大模型文本生成能力
- 用 OpenAI SDK 改 baseURL 即接入聚合端点
- 无需密钥调用图像生成或图生图接口
- 调用免费 Web 搜索接口获取搜索结果

## 场景标签

`模型网关` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L16:  The free, keyless, OpenAI-compatible AI API platform
> L42: **GrexLabs** (https://www.grexlabs.in) is a **free AI API platform** that gives you **one OpenAI-compatible endpoin
> L48: |🔌 **3 API formats**|OpenAI `/v1/chat/completions` · Anthropic `/v1/messages` · Google Gemini `/v1/generateContent`

## 星数曲线

```mermaid
xychart-beta
    title "Grexlabs/grexlabs 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7010a4f8dd49` · [字段定义](../../DATASET.md)*
