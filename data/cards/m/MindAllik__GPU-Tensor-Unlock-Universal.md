# MindAllik/GPU-Tensor-Unlock-Universal

⭐ 60 · C · GPL-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/MindAllik/GPU-Tensor-Unlock-Universal) · 个人维护

**解锁消费级 RTX GPU 半速率 FP16/BF16/TF32 张量核心的工具**

在操作系统驱动绑定前通过易失性寄存器移除 VBIOS 的 FMLA32 半速率限制（不写入 SPI flash），覆盖 Ada/Ampere/Turing 三代 GeForce 卡。Windows 路径经 UI 编译板卡匹配的 BOOTX64.EFI 并以 FAT32 USB 或内置磁盘启动执行；Linux 路径经 DKMS 构建 gpu_unlock.ko 并在早期启动或以 modprobe 热加载。内置硬件自动识别与 PCI ID 锁定、VBIOS ROM 预校验、CUDA PTX JIT 基准对比，以及离线自测试套件。效果持续到下一次冷断电。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Windows UEFI 预启动与 Linux 内核模块双路径解锁，不改写 VBIOS ROM
- NVML/CUDA Driver API/PCI 枚举三源交叉验证硬件并锁定芯片配置
- 内置 7 个 PTX 内核的 BEFORE/AFTER 基准对比（runtime 随机输入）
- 提供 Ada/Ampere/Turing 各自的 payload 链与多 GPU 链式解锁

## 适用场景

- 在 RTX 4090/4070 Ti/3090/2080 Ti 上跑本地推理或训练前恢复完整 FMLA32 吞吐
- 解锁后用内置 PTX 基准对比 STOCK 与 UNLOCKED 的 TFLOP/s
- 多卡环境下对未绑定驱动的副卡热加载解锁

## 场景标签

 · 领域:GPU 硬件/系统工具

## 证据(README 行号)

> L9: **GPU-Tensor-Unlock-Universal** removes this limit in volatile GPU registers before the operating system display dri
> L25:  - **Linux (`./Linux_Launch_UI.sh`)**: Builds and verifies the pinned `610.43.03` firmware assets, stages `gpu_unlo
> L63: 3. In Section `[02]`, verify that `linux-headers`, `dkms` + C compiler (`gcc`/`clang`), and `zstd` are installed (o

## 星数曲线

```mermaid
xychart-beta
    title "MindAllik/GPU-Tensor-Unlock-Universal 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 42 --> 61
    line [43, 44, 46, 48, 49, 51, 52, 53, 54, 55, 59, 60, 60]
```

2026-12-03 43 → 2027-01-02 60（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `75ed7d94971f` · [字段定义](../../DATASET.md)*
