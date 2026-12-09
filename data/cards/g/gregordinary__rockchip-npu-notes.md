# gregordinary/rockchip-npu-notes

⭐ 34 · Shell · CC-BY-4.0 · 推送 2026-12-01 · [GitHub](https://github.com/gregordinary/rockchip-npu-notes) · 个人维护

**面向直接编程 RK3588 NPU 的开发者的硬件与 regcmd 参考笔记**

一组记录 Rockchip RKNPU 硬件模块与寄存器命令接口的研究笔记，按 mainline Linux `rocket` DRM accel 驱动的编程路径组织，覆盖 RK3588（参考目标）及 RK3576/RK3566 的 SoC 差异。内容包括架构总览、uAPI 四个 ioctl、matmul-as-conv 编程模型、数据类型与布局等能力清单、13 项已知硬件问题及规避方法、实测吞吐数据。文档由 AI（主要为 Claude）撰写，准确性不保证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RK3588 NPU 硬件块与 regcmd 接口的参考笔记，经 `rocket` DRM accel 驱动编程
- 13 项已知硬件问题（E1-E13）逐项给出症状与软件规避方法
- 实测三核 matmul 吞吐：fp16 959-971 GOP/s 及量化比率数据
- SoC 差异按芯片分册（RK3588/RK3576/RK3566）并给出移植模式

## 适用场景

- 为 RK3588 编写直接提交 regcmd 的 NPU 用户态程序时查阅寄存器行为
- 调试 NPU 任务挂起或输出错误时对照已知问题清单找规避方法
- 评估 RK3576 移植时确认哪些 RK3588 事实可迁移

## 场景标签

 · 领域:嵌入式硬件/AI 加速器文档

## 证据(README 行号)

> L3: These notes describe the hardware blocks and the register-command interface of the Rockchip
> L5: `rocket` DRM accel driver. They are for developers who program the NPU directly, through `rocket` or another raw
> L10: The documents in rockchip-npu-notes were authored by AI, primarily Claude. They were produced as

## 星数曲线

```mermaid
xychart-beta
    title "gregordinary/rockchip-npu-notes 星数(近 6 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-20", "2026-11-25", "2026-12-03", "2026-12-09"]
    y-axis "stars" 32 --> 36
    line [34, 35, 34, 33, 34, 34]
```

2026-11-10 34 → 2026-12-09 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `43f6c9ccb40b` · [字段定义](../../DATASET.md)*
