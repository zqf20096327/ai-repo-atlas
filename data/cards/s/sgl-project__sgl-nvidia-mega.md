# sgl-project/sgl-nvidia-mega

⭐ 98 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/sgl-project/sgl-nvidia-mega) · 组织维护

**为 SGLang 提供的 NVIDIA megakernel 插件，加速小批量解码与验证**

面向 SGLang 推理运行时的通用插件：对所覆盖的模型，将小批量解码与验证步骤组织为融合内核链，通过 mailbox 与程序化依赖启动传递输出。启动 SGLang 时加 --enable-nvidia-mega 标志即可启用，启动时检查环境并在模型加载后构建 megakernel，其余步骤仍运行 SGLang 自身代码；不加标志则 SGLang 原样运行。README 标注为实验性，覆盖的内核、模型与开关可能变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 以 SGLang 通用插件形式接入，--enable-nvidia-megakernel 开关启用
- 覆盖 DeepSeek、Qwen、GLM、Kimi、MiniMax 等模型的验证与草稿步骤
- B300/B200/GB200（148 SMs）通过 sm148 准入
- EAGLE v2 模型的 topk-1 解码步骤可作为单一 CUDA graph 运行

## 适用场景

- 在 NVIDIA GB/B 系列GPU 上部署 SGLang 推理服务
- 对小批量解码场景尝试 megakernel 加速
- 为受支持的 MoE/MTP 模型启用融合验证与草稿步骤

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: The package is an SGLang
> L9: general plugin.
> L10: Start SGLang with `--enable-nvidia-megakernel` and it checks the setup at

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sgl-nvidia-mega 星数(近 16 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 68 --> 100
    line [70, 71, 74, 83, 84, 85, 86, 87, 88, 90, 91, 92, 94, 95, 98, 98]
```

2026-11-12 70 → 2026-12-11 98（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `cfcee3ef7567` · [字段定义](../../DATASET.md)*
