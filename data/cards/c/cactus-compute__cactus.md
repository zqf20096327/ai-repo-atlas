# cactus-compute/cactus

⭐ 15,610 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/cactus-compute/cactus) · [官网](https://cactuscompute.com) · 组织维护

**消费设备上本地运行文本/语音/视觉模型的 Python 包**

一个 Python 包，在消费设备上本地运行文本、语音与视觉模型：Needle 3 提供工具调用与结构化抽取，Whistle 对七种语言做语音转录并输出词级时间戳，Mirage 描述图像并做结构化抽取，均支持用 `[train]` 额外项微调。引擎与模型权重在首次使用时下载并缓存，推理本地执行、无需 JAX。另含 `cactus-mlx` 适配器在 Apple silicon 上运行 MLX 语言模型并可启动 OpenAI 兼容 API。要求 Python 3.9+；MLX 路径要求 macOS 26+、Python 3.12+。Apache 2.0 许可，含预编译运行时二进制。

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

- 本地工具调用与结构化抽取（Needle 3）
- 七语种语音转录，含词级时间戳与语音嵌入（Whistle）
- 图像描述与结构化抽取，支持自定义图像微调（Mirage）
- Apple silicon 上运行 MLX 模型并提供 OpenAI 兼容本地 API

## 适用场景

- 在手机/本地设备上离线运行语音转录与图像理解
- 本地执行带工具调用的 agent 推理
- 用自己的图片微调视觉模型
- 在 Mac 上本地部署 OpenAI 兼容的语言模型 API

## 场景标签

`微调` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Run text, speech and vision models locally with one Python package. Cactus provides tool calling, structured extract
> L11: Python 3.9 or later. The package downloads and caches the engine and requested model weights on first use. Inferenc

## 星数曲线

```mermaid
xychart-beta
    title "cactus-compute/cactus 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 14813 --> 15682
    line [14885, 14898, 14910, 14919, 14943, 14979, 14997, 15020, 15040, 15053, 15057, 15063, 15109, 15207, 15339, 15376, 15400, 15419, 15444, 15465, 15480, 15516, 15537, 15550, 15571, 15595, 15610]
```

2026-11-24 14,885 → 2026-12-23 15,610（+725）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `bac23a3d0387` · [字段定义](../../DATASET.md)*
