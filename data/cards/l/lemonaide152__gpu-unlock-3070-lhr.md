# lemonaide152/gpu-unlock-3070-lhr

⭐ 3 · PowerShell · GPL-2.0 · 推送 2026-11-01 · [GitHub](https://github.com/lemonaide152/gpu-unlock-3070-lhr) · [官网](https://github.com/lemonaide152/gpu-unlock-3070-lhr#readme) · 个人维护

**给 RTX 3070 LHR 用户提供 FP32 累加张量核心解锁工具与指南**

一套指南与构建套件，通过 UEFI 应用在 Windows 启动前对 GeForce RTX 3070 LHR（GA104，10de:2488）施加 FP32 累加张量核心解锁。流程为：构建 USB 载荷、写入 U 盘、运行只读 probe 生成 PROFILE.BIN、手动引导 unlock EFI 写入速度选择寄存器并执行 PCIe FLR，随后用 verify/mma_rate.py 验证 mma 比值。解锁为易失性，断电即失效。README 明确声明实验性质，仅在一张卡上测试，并要求关闭 Secure Boot、显示器接非 NVIDIA 输出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- UEFI 应用在系统启动前完成解锁，不刷写 VBIOS/PROM
- 构建位级可复现，附 SHA-256 校验与验证脚本
- 实测 mma 比值 0.507 → 1.000，含 llama.cpp prefill 基准
- 提供 probe/unlock 两阶段流程与逐卡 PROFILE.BIN 校验

## 适用场景

- 解锁 3070 LHR 的 FP32 累加速率用于本地推理基准
- 复现该 GPU 解锁流程并验证结果

## 场景标签

 · 领域:硬件/系统工具

## 证据(README 行号)

> L3: A guide and build kit to apply the FP32-accumulate tensor-core unlock to a
> L20: |llama.cpp Qwen3-8B Q4_K_M prefill|+2.3 % to +8.3 % (upper bound, see Expected results)|

## 星数曲线

```mermaid
xychart-beta
    title "lemonaide152/gpu-unlock-3070-lhr 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-05"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-05 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `a63d19ac5345` · [字段定义](../../DATASET.md)*
