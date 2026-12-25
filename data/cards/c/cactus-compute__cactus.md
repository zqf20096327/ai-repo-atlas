# cactus-compute/cactus

⭐ 15,630 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/cactus-compute/cactus) · [官网](https://cactuscompute.com) · 组织维护

**消费设备上本地运行文本/语音/视觉模型的 Python 包**

Cactus 是一个 Python 包，在消费设备上本地运行文本、语音与视觉模型：Needle 3 提供工具调用、结构化抽取与文本嵌入，Whistle 支持 7 种语言的语音转录（含词级时间戳），Mirage 提供图像描述、结构化抽取与自定义微调。包在首次使用时下载并缓存引擎与模型权重，推理本地执行；macOS Apple silicon 上可经 cactus-mlx 运行 CQ 检查点并启动 OpenAI 兼容本地 API。要求 Python 3.9+，MLX 适配需 macOS 26+ 与 Python 3.12+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工具调用、结构化抽取、转录、图像理解与模型微调集中于一个 Python 包
- Whistle 语音转录支持 7 种语言与词级时间戳
- Mirage 支持自有图像数据的微调（cactus-compute[train]）
- cactus-mlx 提供本地 OpenAI 兼容 API 服务

## 适用场景

- 在没有云端依赖的移动或桌面设备上运行推理
- 为本地 Agent 添加工具调用与结构化数据抽取
- 对图像理解模型用自有数据做微调
- 在 Mac 上本地运行 Nemotron CQ 检查点

## 场景标签

`推理引擎` `微调` · 领域:训练与推理

## 证据(README 行号)

> L3: Run text, speech and vision models locally with one Python package. Cactus provides tool calling, structured extract
> L11: Python 3.9 or later. The package downloads and caches the engine and requested model weights on first use. Inferenc
> L52: Run CQ checkpoints with the `cactus-mlx` command, included in this package.

## 星数曲线

```mermaid
xychart-beta
    title "cactus-compute/cactus 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 14838 --> 15702
    line [14910, 14919, 14943, 14979, 14997, 15020, 15040, 15053, 15057, 15063, 15109, 15207, 15339, 15376, 15400, 15419, 15444, 15465, 15480, 15516, 15537, 15550, 15571, 15595, 15610, 15621, 15630]
```

2026-11-26 14,910 → 2026-12-25 15,630（+720）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ae1477f699a4` · [字段定义](../../DATASET.md)*
