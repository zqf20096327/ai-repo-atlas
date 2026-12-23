# youssofal/MTPLX

⭐ 3,056 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/youssofal/MTPLX) · [官网](https://mtplx.com) · 个人维护

**在 Apple Silicon Mac 上运行 Qwen 等大模型的本地推理引擎**

MTPLX 提供 Mac 应用与 CLI 两种形态，在 M1 到 M5 Ultra 的 Apple Silicon 上以自研 C++/Metal V3 引擎运行多款模型（Qwen 4 35B-A3B、Qwen 3.8 Flash Next 125B、Inkling 2 Mini 等）。核心机制包括：原生多 token 预测（MTP）推测解码、DFlash2 块起草、带残差校正的精确拒绝采样以保持无损输出；S-Mode 为默认关闭的可选加速开关，以 INT8 激活/KV 缓存换取速度。服务以 OpenAI/Anthropic 兼容 API 形式在本地端口提供。限制：仅支持 Apple Silicon 与 macOS 14+，各模型按统一内存容量分级。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自定义 C++/Metal V3 引擎，覆盖 M1 至 M5 Ultra 全系 Apple Silicon
- 原生 MTP 推测解码与拒绝采样验证，默认无损输出
- mtplx serve 提供 OpenAI/Anthropic 兼容的本地 API（127.0.0.1:8000）
- 提供 DMG 应用自动检查硬件、推荐与下载适配的模型包

## 适用场景

- 在 Mac 本地跑 Qwen 大模型做编码与视觉任务
- 给 Claude Code、Cursor、Cline 等客户端接入本地模型服务
- 按机器内存容量选择合适的模型量化包

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: MTPLX is the project that brought native multi-token prediction (MTP) to the Mac, rebuilt in custom C++ and Metal f
> L113: Then point OpenCode, Pi, Hermes, Claude Code, Cline, Cursor or anything that speaks the OpenAI or Anthropic API at

## 星数曲线

```mermaid
xychart-beta
    title "youssofal/MTPLX 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2740 --> 3084
    line [2768, 2801, 2829, 2842, 2855, 2860, 2864, 2872, 2882, 2893, 2914, 2960, 2970, 2981, 2998, 3010, 3019, 3022, 3025, 3028, 3029, 3035, 3041, 3044, 3049, 3054, 3056]
```

2026-11-24 2,768 → 2026-12-23 3,056（+288）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b4df10adf11f` · [字段定义](../../DATASET.md)*
