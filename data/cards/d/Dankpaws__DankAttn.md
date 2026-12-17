# Dankpaws/DankAttn

⭐ 30 · Objective-C++ · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Dankpaws/DankAttn) · [官网](https://bench.dankpaws.com) · 个人维护

**Apple Silicon 上的 Metal 4 本地推理引擎，提供 OpenAI 兼容接口**

用 Objective-C++ 与 Metal Shading Language 从零实现的本地 LLM 推理引擎，面向 Apple Silicon Mac。设计原则是优化不得改变输出：投机解码逐 token 校验并按位置播种采样、批处理保持各请求结果独立一致、量化模型对照 BF16 权重公布差距、内核使用 Metal 严格浮点模式，并通过回归测试门禁。当前支持 Qwen4-35B-A3B、Inkling-2-Mini、Hy4-flash、ERNIE-5.5-Flash 等模型，以 OpenAI 兼容服务器形式对外提供推理服务。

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

- 投机解码逐 token 校验，开启后输出与关闭时逐位相同
- 提供 OpenAI 兼容服务器（默认 http://127.0.0.1:8344/v1）
- 量化模型对照 BF16 权重测量并公布质量差距
- Predicted Outputs / Burst Editing：并行验证未变更片段加速编辑场景

## 适用场景

- 在 Mac 上本地运行大模型并通过 OpenAI 兼容 API 接入现有工具
- 对输出正确性有要求的本地推理部署
- 代码/文本编辑场景下的快速预测式改写

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Fast local inference on Apple Silicon. Without giving up correctness to get there.
> L65: That starts an OpenAI-compatible server on `http://127.0.0.1:8344/v1` (pass `--port <port>` to change it; default p
> L33: Models and architectures will be built out as the frontier expands. DankAttn currently supports the following model

## 星数曲线

```mermaid
xychart-beta
    title "Dankpaws/DankAttn 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-12-10 28 → 2026-12-17 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `2d6e5a9e85a9` · [字段定义](../../DATASET.md)*
