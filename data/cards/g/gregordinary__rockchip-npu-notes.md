# gregordinary/rockchip-npu-notes

⭐ 35 · Shell · CC-BY-4.0 · 推送 2026-12-29 · [GitHub](https://github.com/gregordinary/rockchip-npu-notes) · 个人维护

**RK3588 NPU 硬件与寄存器命令接口的编程参考笔记**

记录 Rockchip RKNPU（NVDLA 衍生设计）硬件模块与寄存器命令（regcmd）接口的参考文档，面向通过主线 Linux `rocket` DRM accel 驱动或裸寄存器路径直接编程 NPU 的开发者。内容涵盖 RK3588/RK3576 的芯片参数、三核 CNA→CORE→DPU 流水线、四个 ioctl 的编程模型、支持的数据类型与布局、已知问题清单（E1-E13）及各条目变通方法、matmul 吞吐量等性能实测数据。README 声明文档由 AI（主要是 Claude）撰写，信息准确性不作保证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- RK3588 三核 NPU 各硬件块（PC/CNA/CORE/DPU/PPU）的寄存器范围与功能映射
- regcmd 编程模型：CREATE_BO/SUBMIT/PREP_BO/FINI_BO 四个 ioctl 的用法说明
- 13 条已知硬件问题（E1-E13）附症状与软件变通方法
- 支持 int4/int8/int16、fp16/bf16/tf32 数据类型及 on-chip requant、LUT 激活等能力实测

## 适用场景

- 通过 rocket 驱动直接编写 NPU 寄存器程序时查阅硬件行为
- 排查 NPU 任务超时、输出错误等异常时对照已知问题清单
- 将笔记中的移植模式应用于其他带 RKNPU 的 SoC

## 场景标签

 · 领域:嵌入式硬件/文档

## 证据(README 行号)

> L3: These notes describe the hardware blocks and the register-command interface of the Rockchip NPU, the
> L5: `rocket` DRM accel driver or another raw register-command path. Unless a note says otherwise, it

## 星数曲线

```mermaid
xychart-beta
    title "gregordinary/rockchip-npu-notes 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-16", "2027-01-02"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-12-03 34 → 2027-01-02 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `ea6ab1dc67fb` · [字段定义](../../DATASET.md)*
