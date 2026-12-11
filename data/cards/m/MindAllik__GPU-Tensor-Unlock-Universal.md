# MindAllik/GPU-Tensor-Unlock-Universal

⭐ 49 · C · GPL-2.0 · 推送 2026-11-20 · [GitHub](https://github.com/MindAllik/GPU-Tensor-Unlock-Universal) · 个人维护 · 中文 README

**为 RTX 20/30/40 系显卡解锁 Tensor Core 全速率的驱动前工具**

针对消费级 GeForce RTX 显卡出厂固件将 FMLA32（FP16/BF16/TF32→FP32 累加）设为半速率的限制，提供在操作系统驱动绑定前以易失寄存器方式恢复 2.00x 吞吐的工具链：Windows 经 UEFI USB 预启动路径，Linux 经 gpu_unlock.ko 内核模块。提供 Win/Linux 桌面控制台、多源硬件自动检测与配置锁定、VBIOS 预检校验、内置 CUDA PTX JIT 基准（前后基线对比）以及离线自测套件。不写入 SPI flash，重启冷关机后失效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Windows UEFI USB 与 Linux DKMS 内核模块两条解锁路径
- NVML/CUDA Driver API/PCI 多源硬件自动检测与配置锁定
- 内置 7 种 PTX kernel 基准，保存解锁前后基线对比
- 英文/俄文/中文/印地文多语言 UI 与 Markdown 诊断报告导出

## 适用场景

- 在本地跑 ComfyUI/推理负载前解除显卡 FP16→FP32 半速率限制
- 用内置基准验证解锁后的 Tensor Core 吞吐变化
- 在 Linux 上对未绑定的副卡热加载 gpu_unlock.ko 无需重启

## 场景标签

 · 领域:GPU 硬件工具/AI 基础设施加速

## 证据(README 行号)

> L5: **Pre-driver `FMLA32` Tensor Core unlocker and PTX benchmark console for GeForce RTX 40-series (Ada Lovelace), RTX 3
> L38: 4. **Integrated CUDA PTX JIT Benchmark (`tensor_benchmark.py`)**

## 星数曲线

```mermaid
xychart-beta
    title "MindAllik/GPU-Tensor-Unlock-Universal 星数(近 18 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 23 --> 51
    line [25, 26, 27, 28, 30, 32, 34, 35, 36, 37, 38, 40, 43, 44, 46, 48, 49, 49]
```

2026-11-12 25 → 2026-12-11 49（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `12b96ccc29d6` · [字段定义](../../DATASET.md)*
