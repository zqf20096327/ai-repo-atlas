# sgl-project/sgl-nvidia-mega

⭐ 102 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/sgl-project/sgl-nvidia-mega) · 组织维护

**为 SGLang 提供 NVIDIA megakernel 加速解码与验证的插件**

SGLang 的通用插件包，将所覆盖模型的小批量解码与验证步骤编译为通过 mailbox 与 programmatic dependent launch 串联的融合 kernel 链运行，其余步骤仍走 SGLang 原生代码。通过 --enable-nvidia-megakernel 开关启用，启动时检查环境并在模型加载后构建 megakernel；不启用则 SGLang 不受影响。仅支持 README 表中列出的模型与 GPU 组合（GB300/B300/B200/GB200/Rubin 等），状态为实验性，接口可能变动。安装依赖 SGLang CUDA 13 镜像。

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

- 将小批量 decode/verify 步骤运行为融合 megakernel 链
- SGLang 通用插件，--enable-nvidia-megakernel 开关启用，无开关时不改变行为
- 覆盖 DeepSeek/Qwen/GLM/Kimi/MiniMax/ERNIE 等模型的 draft verify 与 decode 步骤
- 不支持的硬件或配置会在启动时停止并列出原因

## 适用场景

- 在 NVIDIA GB300/B300 等数据中心 GPU 上加速 SGLang 的解码与投机验证
- 为 SGLang 部署的受支持大模型开启 megakernel 推理路径
- 验证特定 GPU/张量并行组合下的模型解码性能

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: NVIDIA megakernels for SGLang. For each
> L8: The package is an SGLang
> L9: general plugin.
> L13: `NVIDIA megakernel: active (…)`. Without the flag, SGLang runs untouched.

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sgl-nvidia-mega 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 86 --> 103
    line [87, 88, 90, 91, 92, 94, 95, 98, 99, 100, 102, 102]
```

2026-11-24 87 → 2026-12-23 102（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5e5c209028dd` · [字段定义](../../DATASET.md)*
