# axel-labs-inc/prism

⭐ 19 · HTML · MIT · 推送 2026-12-21 · [GitHub](https://github.com/axel-labs-inc/prism) · [官网](https://axel-labs.com/prism) · 组织维护

**MoE/混合注意力 LLM 推理遥测的 3D 可视化浏览器**

Axel Prism 以浏览器形式提供 LLM 推理过程的 3D 遥测查看器：展示 token 流、路由器 logits、专家权重瓦片、循环记忆状态、Logit Lens 等内部量，数据来自 SSE 实时流或录制的 tokens-v1 JSON 轨迹，并明确区分实时/模拟/录制来源。零 npm 依赖，Node 20+ 下通过 npx 运行；内置六条 RTX PRO 6000 Blackwell 录制轨迹，原生支持 Qwen4-35B-A3B 与 DeepSeek-V4.1 两种架构，其他拓扑走自适应模式，并可对接任意 OpenAI 兼容服务器或自定义 Python 发布器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 SSE/HTTP 实时端点或 tokens-v1 JSON 录制轨迹查看推理内部量
- 原生 3D 支持 Qwen4-35B-A3B 与 DeepSeek-V4.1-Flash-1214 拓扑，其他拓扑自适应渲染
- 明确标注 LIVE ENGINE / SIMULATED LIVE / RECORDED TRACE 来源与 REAL GPU 徽章
- 提供 Python 发布器（PyTorch/vLLM/SGLang/MLX）与 OpenAI 兼容代理两种接入方式

## 适用场景

- 可视化观察 MoE 模型每层专家路由与权重分布
- 回放并逐层分析录制的推理轨迹（吞吐、路由分歧）
- 将自有推理引擎的遥测接入通用查看协议

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **Real-time 3D inference microscope and telemetry explorer for modern MoE & hybrid-attention LLMs, with native 3D su
> L90: Prism connects to any local or remote server implementing two tiny read-only endpoints:
> L112: ### Option 2: Any OpenAI-Compatible Server (vLLM / SGLang / llama.cpp / Ollama / MLX)

## 星数曲线

```mermaid
xychart-beta
    title "axel-labs-inc/prism 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-30", "2026-12-31"]
    y-axis "stars" 7 --> 20
    line [8, 10, 11, 16, 18, 19, 19]
```

2026-12-16 8 → 2026-12-31 19（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4fa87c7f68e2` · [字段定义](../../DATASET.md)*
