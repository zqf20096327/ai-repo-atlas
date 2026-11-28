# sgl-project/sgl-nvidia-mega

⭐ 91 · Python · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/sgl-project/sgl-nvidia-mega) · 组织维护

**SGLang 的 NVIDIA megakernel 插件：融合 decode/verify 步骤**

SGLang 的 NVIDIA megakernel 插件：将受支持模型的小批量 decode 与 verify 步骤作为融合内核链运行，经 mailbox 与程序化依赖启动传递输出，替代逐算子执行。由 --enable-nvidia-megakernel 开关启用；不带该标志时 SGLang 按原样运行。覆盖特定模型与 GPU（GB300/B300/B200/GB200/Rubin）；不支持的配置在启动时停止并列出原因。实验性阶段。依赖 SGLang CUDA 13 镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- decode 与 verify 步骤以融合内核链运行（mailbox + 程序化依赖启动）
- --enable-nvidia-megakernel 开关启用，不带标志时 SGLang 原样运行
- EAGLE v2 模型可将 topk-1 decode 步作为单个 CUDA graph 运行（默认关闭）
- 不支持的配置在启动时停止并逐一列出原因

## 适用场景

- 在 GB300/B300 GPU 上运行受支持模型的小批量解码
- 加速推测解码的 verify 步骤（EAGLE/MTP/DFlash）
- 在 SGLang 部署中按开关试验 megakernel，不加标志则保持原行为

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: The package is an SGLang
> L9: general plugin.
> L10: Start SGLang with `--enable-nvidia-megakernel` and it checks the setup at

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sgl-nvidia-mega 星数(近 24 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28"]
    y-axis "stars" 21 --> 97
    line [27, 29, 34, 37, 40, 42, 43, 44, 27, 49, 64, 68, 70, 71, 74, 83, 84, 85, 86, 87, 88, 90, 91, 91]
```

2026-10-26 27 → 2026-11-28 91（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `53824d8c6870` · [字段定义](../../DATASET.md)*
