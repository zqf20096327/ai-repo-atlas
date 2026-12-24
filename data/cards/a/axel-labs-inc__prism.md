# axel-labs-inc/prism

⭐ 18 · HTML · MIT · 推送 2026-12-21 · [GitHub](https://github.com/axel-labs-inc/prism) · [官网](https://axel-labs.com/prism) · 组织维护

**面向开发者的 MoE/混合注意力 LLM 推理遥测 3D 可视化浏览器**

以浏览器为载体的推理遥测探查工具：通过 SSE/HTTP 接入本地或远程推理引擎，或离线回放 tokens-v1 JSON 录制，实时展示 token 流、路由器 logits、专家权重、循环记忆状态、注意力束、SwiGLU 激活与去量化权重瓦片等内部张量。零 npm 依赖，需 Node 20+ 运行本地服务器；原生 3D 渲染仅覆盖 Qwen4-35B-A3B 与 DeepSeek-V4.1-Flash-1214 两种拓扑，其他拓扑进入自适应层级。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时 SSE/HTTP 流式遥测与离线 trace 回放双模式
- 区分 LIVE ENGINE / SIMULATED LIVE / RECORDED TRACE 的来源标注
- 接入任意实现两个只读端点的推理服务器，附带 Python Publisher 与 OpenAI 兼容代理
- 内置五段 RTX PRO 6000 Blackwell 真实录制 trace

## 适用场景

- 逐 token 追踪模型内部的路由与激活过程
- 接入自建推理引擎的 forward hook 查看内部张量
- 通过 OpenAI 兼容代理查看 token 时序与 top-5 logprobs
- 离线回放录制 trace 进行离线分析

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **Real-time 3D inference microscope and telemetry explorer for modern MoE & hybrid-attention LLMs, with native 3D su
> L80: Prism connects to any local or remote server implementing two tiny read-only endpoints:
> L121: - **Model geometry:** Native 3D Backbone, Layer X-Ray, and microscopes render for both **`Qwen4-35B-A3B`** (`40` l

## 星数曲线

```mermaid
xychart-beta
    title "axel-labs-inc/prism 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 7 --> 19
    line [8, 10, 11, 16, 18, 18]
```

2026-12-16 8 → 2026-12-24 18（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `b6fcde3ad5bf` · [字段定义](../../DATASET.md)*
