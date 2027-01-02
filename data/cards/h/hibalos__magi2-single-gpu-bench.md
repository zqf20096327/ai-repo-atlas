# hibalos/magi2-single-gpu-bench

⭐ 8 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/hibalos/magi2-single-gpu-bench) · 个人维护

**面向单卡用户的 482B MAGI-2 视频模型优化与基准复现套件**

针对 Sand AI MAGI-2（482B，INT4 ConvRot，官方建议 8×~240GB GPU）的推理，该仓库在两张消费/工作站级单卡（RTX PRO 6000 96GB 与 RTX 5070 Ti 16GB）上记录、打包并复现一系列优化：权重流式传输调参、SageAttention 2++、12-step Damped AB2、GGUF 预加载、可选 MAGI-2→MiniMax H3 两段混合管线，并给出带 SSIM/PSNR、能耗（Wh）与原始遥测数据的可复现基准。通过 ComfyUI-MAGI2Wrapper 封装运行，提供 unittest CPU 测试（无需 GPU）、CLI 基准脚本与分平台的详细指南文档。限制：仅覆盖文中实测的两类 sm_120 硬件，权重下载体积约 260–300GB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RTX PRO 6000 上 25fps 渲染从 12m11s 优化至 6m06s 的分阶段记录
- 16GB RTX 5070 Ti 上通过权重流式传输与 K 调参实现单步约 48 秒
- CPU 端单元测试可在无 GPU 环境下 <2 秒验证求解器与提示词哈希
- 12 个对比 MP4、SSIM/PSNR 数据与原始遥测 JSON 随仓库提供

## 适用场景

- 在单张 96GB 或 16GB NVIDIA 卡上复现 MAGI-2 视频生成基准
- 参考分阶段优化路径（SageAttention/AB2/GGUF 预加载）调优自己的推理管线
- 需要跨 GPU 可比的视频生成质量与能耗数据时查阅其 SSIM/PSNR 与 Wh 记录

## 场景标签

`视频生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L11: Sand AI's **482B** joint video+audio model **MAGI-2** officially specifies **8× ~240GB GPUs** for BF16 inference. U
> L33: 1. **Verify AB2/paired-`u` solver, Win32 `v1`–`v5` guards, prompt hashes & CPU test suite** (no GPU required, <2 se
> L50:  - **Linux 96GB** (see docs/LINUX_96GB_GUIDE.md for SageAttention 2++ `sm_120` build):

## 星数曲线

```mermaid
xychart-beta
    title "hibalos/magi2-single-gpu-bench 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 5 --> 9
    line [6, 8, 8]
```

2026-12-30 6 → 2027-01-02 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e7995e71e1d7` · [字段定义](../../DATASET.md)*
