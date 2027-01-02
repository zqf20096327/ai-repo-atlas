# Cinderella-Man/ComfyUI-GPU-Offload

⭐ 5 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Cinderella-Man/ComfyUI-GPU-Offload) · 个人维护

**ComfyUI 多卡显存卸载插件：把装不下的权重放到第二张卡**

ComfyUI 的自定义节点包：当模型超出主卡显存且系统 RAM 不足以容纳剩余部分时，将溢出权重保存在第二张卡（AMD Radeon/Intel Arc 通过 VRAMShare，或多张 NVIDIA 卡）的显存中，替代 ComfyUI 默认的每步从磁盘重读，从而减少磁盘读取。不新增节点、不改动工作流。依赖 ComfyUI v0.49.0、两张及以上卡与 git，仅限 Linux，作者声明为实验性。收益取决于 PCIe 插槽布局、磁盘速度与 RAM 大小；RAM 充足或模型能装下单卡时无提速。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 NVIDIA+AMD/Intel 混合卡与多 NVIDIA 卡（含 CUDA P2P）
- 无需新节点或工作流改动
- NVIDIA 卡上输出与 ComfyUI 原生逐像素一致
- 按磁盘速度自动选择 RAM 优先或副卡优先策略

## 适用场景

- RAM 不足以装下模型剩余部分时减少每步磁盘重读
- 利用闲置的 AMD Radeon 显存辅助 NVIDIA 卡跑大模型
- 小内存（8-12 GB）机器上提速 ComfyUI 图像生成

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L1: # ComfyUI-GPU-Offload
> L4: reads that part from the disk again at every step. This package keeps it in another card's memory instead, **an AMD
> L17: - **Who it is for:** ComfyUI on Linux, models that do not fit your card, not enough RAM to hold the rest, and a sec
> L148: - **Two or more NVIDIA cards: partly.** ComfyUI-MultiGPU's DisTorch2 keeps part of a model on a second NVIDIA card

## 星数曲线

```mermaid
xychart-beta
    title "Cinderella-Man/ComfyUI-GPU-Offload 星数(近 3 点)"
    x-axis ["2026-12-20", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-20 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `c87c6ea2048d` · [字段定义](../../DATASET.md)*
