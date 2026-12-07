# Atlas-Inf/atlas

⭐ 51 · Rust · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/Atlas-Inf/atlas) · [官网](https://atlasinference.dev) · 个人维护

**本地 LLM 推理引擎：在自有硬件上一条命令运行模型**

纯 Rust 编写的本地推理引擎，单一二进制（约75 MB）附带预编译内核，无 Python、无 PyTorch 依赖，启动时从 config.json 自动选择内核。同一引擎统一覆盖 NVIDIA DGX Spark/GB10 与 AMD Strix Halo，提供 OpenAI、Anthropic 与 Responses 兼容 API 端口，支持流式、视觉、工具调用。当前支持 GB10 与 Strix Halo，另有实验性 Apple Silicon 后端；内核按硬件与模型组合逐一调优。以 AGPLv3 社区版发布，并声明双许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 单二进制，零 Python/PyTorch 依赖
- 同一引擎统一支持 NVIDIA GB10 与 AMD Strix Halo
- 同端口提供 OpenAI、Anthropic、Responses 兼容 API
- 按硬件与模型组合提供预编译定制内核

## 适用场景

- 在本地 DGX Spark 或 Strix Halo 上离线运行 LLM
- 用 OpenAI 兼容接口给本地应用接入自托管模型
- 不依赖云 API 在桌面机器上做推理部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L26: Atlas is an open source, pure Rust local AI inference engine built to run uniformly across NVIDIA (DGX Spark / GB10
> L6:  Pure Rust inference. Zero dependencies. One command.

## 星数曲线

```mermaid
xychart-beta
    title "Atlas-Inf/atlas 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-20", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-07"]
    y-axis "stars" 35 --> 52
    line [36, 40, 41, 42, 43, 44, 45, 46, 47, 48, 51]
```

2026-11-07 36 → 2026-12-07 51（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `a8696ade54c3` · [字段定义](../../DATASET.md)*
