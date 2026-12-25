# sgl-project/sgl-nvidia-mega

⭐ 102 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/sgl-project/sgl-nvidia-mega) · 组织维护

**为 SGLang 提供 NVIDIA megakernel 融合内核的通用插件**

SGLang 的通用插件包：对支持的模型，将 small-batch decode 与 verify 步骤编译为通过 mailbox 和 programmatic dependent launch 串联的融合内核链（megakernel），而非逐 op 执行。启动时加 `--enable-megakernel` 即在模型加载后构建内核并覆盖对应步骤，其余步骤仍走 SGLang 原生代码；不加该标志则行为不变。README 声明为实验性，覆盖的内核、模型与开关可能变化。通过 SGLang CUDA 13 镜像运行，源码 pip 安装。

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

- 以 SGLang 通用插件形式提供，`--enable-megakernel` 开关启用，关闭时 SGLang 原样运行
- decode/verify 步骤以融合内核链执行，通过 mailbox 与 programmatic dependent launch 传递输出
- 覆盖 DeepSeek、Qwen、GLM、Kimi、ERNIE、MiniMax 等模型的验证与草稿步骤
- 不支持的配置在启动时阻止服务器启动并列出全部原因

## 适用场景

- 在 NVIDIA 数据中心 GPU 上以 megakernel 方式运行 SGLang 的小批量 decode/verify
- 为 EAGLE/MTP/DSpark 等推测解码步骤启用融合内核
- 在 GB200/GB300/B200/B300/Rubin 等平台部署 SGLang 推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: NVIDIA megakernels for SGLang. For each
> L8: The package is an SGLang
> L10: Start SGLang with `--enable-megakernel` and it checks the setup at

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sgl-nvidia-mega 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-25"]
    y-axis "stars" 89 --> 103
    line [90, 91, 92, 94, 95, 98, 99, 100, 102, 102]
```

2026-11-26 90 → 2026-12-25 102（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3e413bd3be18` · [字段定义](../../DATASET.md)*
