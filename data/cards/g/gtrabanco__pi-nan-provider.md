# gtrabanco/pi-nan-provider

⭐ 23 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/gtrabanco/pi-nan-provider) · [官网](https://cloud.nan.builders/r/7GK06FX8) · 个人维护

**为 pi agent 接入 NaN.builders API 的模型提供方插件**

pi 的 provider 插件：通过 pi.registerProvider() 注册 nan 提供方（OpenAI 兼容 API），并注册 TTS/STT/嵌入/重排/语音五个媒体工具与十二个 GPU 工具。内置双层模型目录（构建时回退+在线 /v1/models 合并）、载荷净化器、上下文溢出重试、截断流重试、准入限流（shadow/enforce）等机制。要求 pi ≥ 1.4.0，认证通过 NAN_API_KEY 或 /login 存储凭据。面向 pi agent 用户接入 NaNBuilders 的模型与工具。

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

- 经 pi.registerProvider() 注册 OpenAI 兼容的 NaN API 提供方
- 五个媒体工具（nan_tts/nan_stt/nan_embed/nan_rerank/nan_voices）与十二个 nan_gpu_* 工具
- 双层模型目录：构建时回退合并在线 GET /v1/models，含能力标注
- 准入层（shadow/enforce）滑动窗口限流与上下文溢出/截断流重试

## 适用场景

- 在 pi agent 中通过 NaN API key 使用 NaN 提供的模型
- 调用 NaN 的 TTS/STT/嵌入/重排等媒体工具
- 管理 GPU 工具与每模型 compat 覆盖配置

## 场景标签

 · 领域:LLM 基础设施/接入层

## 证据(README 行号)

> L6: NaN Builders model provider + native media tools for pi.
> L8: Registers the `nan` provider via `pi.registerProvider()` using NaN's OpenAI-compatible API (`https://api.nan.builder
> L11: > **Requirements:** pi **≥ 1.4.0** (peer range `^1.4.0`). The package is verified against **pi 1.11.0 / pi-ai 1.11.

## 星数曲线

```mermaid
xychart-beta
    title "gtrabanco/pi-nan-provider 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-28"]
    y-axis "stars" 14 --> 24
    line [15, 18, 19, 20, 22, 23, 23]
```

2026-11-29 15 → 2026-12-28 23（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `72385be05ae3` · [字段定义](../../DATASET.md)*
