# gpillon/ignis

⭐ 84 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/gpillon/ignis) · 个人维护

**单张 RTX 显卡上的本地 LLM/图像推理引擎，服务编码 agent**

面向 NVIDIA RTX 显卡（30 系起、12GB 起）的专用推理引擎，服务 Qwen3.8-27B、Flash-Next 125B MoE 与 Qwen-Image-2.1-Turbo，定位为编码 agent 主代理加子代理同时访问一张卡的负载形态。提供 OpenAI 兼容 HTTP API、Playground、Monitor 与 Prometheus 指标，全部打包在单个二进制中；模型可在不重启的情况下切换，空闲五分钟后卸载。Rust 负责调度与服务，前向计算在 C++/CUDA 库中。发布物面向 compute capability 8.6 与 12.0，NVFP4 构建仅限 Blackwell 32GB 以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API、Playground、Monitor、Prometheus 指标打包在单个二进制
- 支持 8 条常驻解码 lane 的批量轮次与分页 KV 缓存
- 服务器可在不重启的情况下切换模型，空闲模型 5 分钟后自动卸载
- 支持 DFlash2 投机解码、YaRN 上下文扩展与图像输入/生成路由

## 适用场景

- 在一张 RTX 5090 上本地运行 Qwen3.8 服务编码 agent
- 通过 OpenAI 兼容 API 接入本地代码助手客户端
- 在同一台机器上按需在文本模型与图像生成模型间切换

## 场景标签

`推理引擎` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L7:  OpenAI-compatible HTTP API &nbsp;·&nbsp; Rust core &nbsp;·&nbsp; C++/CUDA kernel leaf &nbsp;·&nbsp; one RTX card
> L60: completions over the OpenAI v1 API, and is shaped around the workload a
> L129: Take a build from **Releases** — a

## 星数曲线

```mermaid
xychart-beta
    title "gpillon/ignis 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 66 --> 85
    line [67, 70, 71, 72, 74, 75, 76, 79, 80, 81, 82, 83, 84]
```

2026-11-19 67 → 2026-12-18 84（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `064cff5cd9ed` · [字段定义](../../DATASET.md)*
