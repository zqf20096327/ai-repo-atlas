# tongchen126/LiteNPU

⭐ 33 · Python · BSD-2-Clause · 推送 2026-12-19 · [GitHub](https://github.com/tongchen126/LiteNPU) · 个人维护

**面向 LiteX FPGA 的可配置量化神经网络加速器与部署栈**

开源端到端 NPU 设计：提供 Migen/LiteX 实现的 tile 计算引擎、将静态量化 ONNX 图编译为 .pkg.bin 包的编译器、C99 推理运行时，以及裸机、RISC-V Linux、PCIe、AXI 四类参考部署。硬件位流一次综合，换模型只需重新编译包并在运行时加载，能力掩码校验不匹配即拒绝；不支持的算子回落 CPU。支持与 ONNX Runtime、ExecuTorch 适配卸载子图，并有 mock:// 后端供无板开发。仅支持 INT8/INT4 量化图，非 FP32/FP16。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 位流一次构建，模型以 .pkg.bin 包在运行时秒级切换
- 编译器生成执行调度+权重+硬件能力掩码，加载时快速失败校验
- 四类参考部署：裸机 SoC、RISC-V Linux、PCIe 主机、AXI IP 导出，另有 mock:// 无板仿真
- 全栈位精确：Python 黄金模拟器、C 运行时、RTL 仿真与实机结果一致

## 适用场景

- 在 FPGA SoC 上为相机/ISP 流水线部署量化视觉模型
- 通过 PCIe 把 FPGA 板作为主机侧推理加速器
- 在无 FPGA 的情况下用 mock:// 后端验证模型精度
- 将 NPU 作为 AXI IP 集成到既有 SoC 设计

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **A configurable, quantized neural-network accelerator and deployment stack for LiteX FPGA systems.**
> L5: LiteNPU gives you a reusable Migen/LiteX tile engine, an ONNX model compiler, a C inference runtime, and ready-to-ru
> L22: 3. **Choose your runtime:** Run the **Bare-Metal** C99 runtime directly on the SoC (with optional RTL Wishbone feed

## 星数曲线

```mermaid
xychart-beta
    title "tongchen126/LiteNPU 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21"]
    y-axis "stars" 0 --> 36
    line [3, 13, 15, 33]
```

2026-12-16 3 → 2026-12-21 33（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `5cd854a64dfe` · [字段定义](../../DATASET.md)*
