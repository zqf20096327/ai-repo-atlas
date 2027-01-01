# raspoli/mlx-serve

⭐ 25 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/raspoli/mlx-serve) · 个人维护

**Apple Silicon 本地推理服务器：按需热切换 MLX 模型**

运行于 Apple Silicon Mac 的本地推理服务器，通过 OpenAI 兼容 API 提供六类 MLX 模型：文本、视觉、嵌入、TTS、STT 与决策（Laya）。按需加载且同一时刻只加载一个模型以适配统一内存，文本/视觉模型以子进程隔离运行，空闲超时自动卸载，支持 KV 缓存、模型管理 API（预载/卸载/删除/从 HuggingFace 拉取）、请求指标与可选 API key 鉴权，通过 models.yaml 增配模型。限制：仅支持 M1+ Mac 与 macOS 13+，不支持 Docker 部署（无 Metal 访问）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 热切换六类 MLX 模型，同一时刻仅加载一个以适配统一内存
- OpenAI 兼容 API，可对接 LiteLLM / OpenAI SDK / 直接 HTTP
- 文本/视觉模型子进程隔离，空闲 10 分钟自动卸载释放内存
- 提供 TTFT/TPS/延迟指标、内存监控与模型管理 API

## 适用场景

- 在 Mac 本地通过 OpenAI 兼容 API 运行 MLX 文本与视觉模型
- 本地托管嵌入、TTS、STT 服务供应用调用
- 配合 LiteLLM 与 Docker 无状态服务组成 Mac 主机推理栈

## 场景标签

`推理引擎` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L9: Local inference server for Apple Silicon that hot-swaps MLX models on demand — text, vision, embeddings, TTS, STT, a
> L59: - **OpenAI-compatible API** — drop-in with LiteLLM, any OpenAI SDK, or direct HTTP
> L66: - **Observability** — request metrics (TTFT, TPS, latency), memory monitoring, lifecycle event log, dashboard endpo

## 星数曲线

```mermaid
xychart-beta
    title "raspoli/mlx-serve 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-01"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-12-03 24 → 2027-01-01 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2aea800a541a` · [字段定义](../../DATASET.md)*
