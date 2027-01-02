# IxMxAMAR/SageAttention-RDNA4

⭐ 25 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/IxMxAMAR/SageAttention-RDNA4) · 个人维护

**AMD RX 9070/9070 XT 专用量化 attention 内核，加速 ComfyUI 出图**

面向 AMD RDNA4 (gfx1201) 显卡的 sageattention 替代构建：提供覆盖 head_dim 32–256 的 int8 attention HIP 内核，支持 attention mask、causal 模式与 fp8_linear 层；短调用与需梯度的调用回退到 PyTorch SDPA。Windows 提供预编译 wheel，Linux 需源码编译；ComfyUI 用户通过 --use-sage-attention 开关即插即用，另带 fp8_scaled 检查点节点与基准脚本。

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

- 覆盖 32–256 全部 head 尺寸的 int8 Q·K 与 P·V 内核（int32 精确累加）
- v0.8 起支持 attention mask 与 causal 模式，Q/K 带 Hadamard 旋转降误差
- 短调用自动转交 PyTorch SDPA，NaN/Inf 传播行为与 SDPA 一致
- Windows 预编译 wheel，ComfyUI 经 --use-sage-attention 无代码改动启用

## 适用场景

- 在 RX 9070/9070 XT 上给 ComfyUI 的文生图/视频模型加速采样
- 运行带 regional prompting 或 padded prompt 节点的带 mask attention 调用
- 对 fp8_scaled 检查点用 fp8 linear 层减少每步耗时

## 场景标签

`图像生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L3: Quantized attention for AMD Radeon RX 9070 / RX 9070 XT (RDNA4, `gfx1201`) on Windows, and on Linux
> L4: when built from source. It is a drop-in build of the `sageattention` package: ComfyUI users get it
> L5: through the usual `--use-sage-attention` switch, with no node and no code change.

## 星数曲线

```mermaid
xychart-beta
    title "IxMxAMAR/SageAttention-RDNA4 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 26
    line [15, 16, 17, 18, 19, 20, 21, 22, 23, 25, 25]
```

2026-12-03 15 → 2027-01-02 25（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `15e2cb61cebd` · [字段定义](../../DATASET.md)*
