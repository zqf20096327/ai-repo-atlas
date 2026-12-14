# gahingwoo/woa-rk3576-npu

⭐ 3 · C · GPL-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/gahingwoo/woa-rk3576-npu) · 个人维护 · 中文 README

**让 RK3576 NPU 在 Windows on Arm 上运行 LLM 的驱动与运行时移植**

面向 Rockchip RK3576 开发板的 Windows on Arm 软件包：KMDF 内核驱动（rknpu.sys）支持双 NPU 核与驱动管理的 IOMMU，并移植了 charsiu LLM 运行时，使在 Linux 上跑 NPU 的模型在 Windows 上同样可运行。文档给出 Llama-3.2-1B Q8_0 在 TaishanPi 3M 上 16.12 tok/s 的解码速率。当前无正式 release，驱动与 charsiu 产物来自 CI；-TaishanPi 3M 已板测，Radxa ROCK 4D 仅验证驱动绑定。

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

- KMDF 内核驱动支持 RK3576 双 NPU 核与驱动管理的 IOMMU
- 移植 charsiu 运行时，支持 chars​​iu_run 与 charsiu serve
- 内置 NPU 性能计数器与 SUBMIT 阶段计时工具
- 附 Llama-3.2-1B 的实测基准数据

## 适用场景

- 在 RK3576 板卡的 Windows on Arm 系统上启用 NPU 推理
- 在 Windows 上运行原本仅支持 Linux NPU 路径的模型
- 为 RK3576 NPU 驱动开发提供架构与测试参考

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: The Rockchip RK3576 NPU under Windows on Arm: a KMDF driver (`rknpu.sys`)
> L6: and a port of the charsiu LLM

## 星数曲线

```mermaid
xychart-beta
    title "gahingwoo/woa-rk3576-npu 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-14"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-14 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `50b87d8dac5f` · [字段定义](../../DATASET.md)*
