# gtrabanco/pi-nan-provider

⭐ 23 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/gtrabanco/pi-nan-provider) · [官网](https://cloud.nan.builders/r/7GK06FX8) · 个人维护

**为 pi 注册 NaN.builders 模型 provider 与原生媒体工具的插件**

该插件面向 pi（≥1.4.0）平台，通过 pi.registerProvider() 注册 NaN.builders 的 OpenAI 兼容 API 作为模型 provider，并注册五个媒体工具（TTS、STT、embed、rerank、voices）与一个延迟加载的 feedback 工具。机制上包含双层模型目录（构建时回退目录合并线上 /v1/models）、严格载荷清洗器、上下文溢出重试、截断流重试、推理强度控制与熔断器、mid-conversation system 消息、模型事实导出与 credits 用量报表。需获取 NaN API key 并通过环境变量或 /login 认证。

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

- 注册 nan provider 接入 NaN.builders 的 OpenAI 兼容 API，并注册 5 个原生媒体工具
- 双层模型目录：构建时回退目录与线上 /v1/models 合并，按 key 过滤可调用模型
- 严格载荷清洗器将 /chat/completions 请求体重写为 NaN 发布的 schema
- 上下文溢出与截断流的重试机制、推理-only 熔断器（阈值可配置）

## 适用场景

- 在 pi 中通过 NaN.builders API 调用聊天与图像生成模型
- 在会话内直接调用 TTS/STT/embed/rerank 媒体工具
- 查看 credits 余额与逐模型用量明细

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: NaN Builders model provider + native media tools for pi.
> L9: Registers the `nan` provider via `pi.registerProvider()` using NaN's OpenAI-compatible API (`https://api.nan.builder

## 星数曲线

```mermaid
xychart-beta
    title "gtrabanco/pi-nan-provider 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-25"]
    y-axis "stars" 14 --> 24
    line [15, 18, 19, 20, 22, 23, 23]
```

2026-11-26 15 → 2026-12-25 23（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `821648a40fb1` · [字段定义](../../DATASET.md)*
