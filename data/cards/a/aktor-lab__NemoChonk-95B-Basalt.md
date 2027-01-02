# aktor-lab/NemoChonk-95B-Basalt

⭐ 10 · MIT · 推送 2026-12-29 · [GitHub](https://github.com/aktor-lab/NemoChonk-95B-Basalt) · [官网](https://aktorlab.com) · 组织维护

**在 Blackwell GPU 本地运行 Mistral NemoChonk 95B 的验证配方与打包**

面向在 NVIDIA Blackwell GPU 上本地运行 mistralai/NemoChonk-Nano-95B-A7B-Preview 的部署配方仓库：以单个 .basalt 打包文件（61.92 GB，MXFP4 路由专家 + MXFP8 线性投影 + 内置 tokenizer 与 MTP3 drafter）分发模型，附带可选的 Hessian 校准 EXL3 .ncto 覆盖层以降低每 token 权重读取量。README 记录了多轮提交的内核优化（split-K MQA、目标 LM head 两阶段粗筛、PDL 流水线等），并给出在 RTX PRO 6000 与 DGX Spark 上的实测 tok/s 表、128K needle 测试与 compute-sanitizer 验证结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 .basalt 打包（61.92 GB）含 MXFP4/MXFP8 权重、tokenizer 与 MTP3 drafter
- 可选 EXL3 .ncto 覆盖层降低每 token 权重流量至 3.16 GB/tok
- 提供 RTX PRO 6000 Blackwell 14 单元 ABBA 实测吞吐表与 128K needle 测试
- 通过 compute-sanitizer memcheck/racecheck/synccheck 与 CPU 双架构 CTest 验证

## 适用场景

- 在单张 RTX PRO 6000 96GB 上本地部署 NemoChonk 95B 推理
- 在 DGX Spark GB10 128GB 上按此配方运行该模型
- 需要 1M 上下文与 Pixtral 视觉能力的本地推理部署

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: # NemoChonk-Nano-95B on Basalt
> L14: Run Mistral AI's **`mistralai/NemoChonk-Nano-95B-A7B-Preview`** (95B total / 7B active MoE, 1M max context, built-i
> L19: > **Hardware & Prerequisites:** Requires **NVIDIA Blackwell (`sm_120` / `sm_121`)**, **CUDA 13.0+**, **CMake 3.24+*

## 星数曲线

```mermaid
xychart-beta
    title "aktor-lab/NemoChonk-95B-Basalt 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 11
    line [4, 5, 6, 7, 9, 10, 10]
```

2026-12-21 4 → 2027-01-02 10（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `a450896a510c` · [字段定义](../../DATASET.md)*
