# gahingwoo/woa-rockchip-npu

⭐ 7 · C · GPL-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/gahingwoo/woa-rockchip-npu) · [官网](https://uefi.gahingwoo.com/windows/) · 个人维护

**让 Rockchip NPU 在 Windows on Arm 上运行模型的驱动与运行时**

为 Rockchip SoC（RK3576 已支持，RK3588 进行中）提供 Windows on Arm 下的 KMDF 内核驱动 rknpu.sys，并移植 charsiu LLM 运行时，使在 Linux 下跑 NPU 的模型能在 Windows 下运行。当前无正式 release，驱动与 charsiu 以 CI 构建产物形式分发；部分功能（SUBMIT 计时、charsiu 命令、serve、安装器）仅 CI 验证。实测 Llama-3.2-1B Q8_0 在 TaishanPi 3M 上解码 16.12 tok/s，为同板 Linux 的 89%。采用 GPL-2.0-only 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- RK3576 的 KMDF 驱动，支持双 NPU 核心与驱动管理的 IOMMU
- charsiu LLM 运行时的 Windows 移植（charsiu_run、charsiu serve）
- RK3576 NPU 性能计数器与 submit-stats 计时工具
- Llama-3.2-1B Q8_0 实测 16.12 tok/s 解码

## 适用场景

- 在 Windows on Arm 的 RK3576 开发板上通过 NPU 运行 LLM
- 为 Rockchip NPU 编写或调试 Windows 内核驱动
- 对比 Linux 与 Windows 下 NPU 推理性能

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Rockchip NPUs under Windows on Arm: a KMDF driver (`rknpu.sys`) and a
> L6: port of the charsiu LLM runtime,
> L8: RK3576 is supported; RK3588 support is in progress.

## 星数曲线

```mermaid
xychart-beta
    title "gahingwoo/woa-rockchip-npu 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 8
    line [4, 5, 6, 7, 7]
```

2026-12-16 4 → 2027-01-02 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `0572e55d7074` · [字段定义](../../DATASET.md)*
