# yassinsolim/caldera

⭐ 36 · C++ · MIT · 推送 2026-12-22 · [GitHub](https://github.com/yassinsolim/caldera) · 个人维护

**面向 AMD Radeon GPU 的本地 LLM 推理引擎与 OpenAI 兼容服务器**

单二进制、零依赖的 AMD ROCm/HIP 推理引擎，从 Basalt 分叉而来，覆盖 RDNA 2/3/3.5/4 多代 Radeon GPU（Linux 与 Windows），提供 OpenAI 兼容 API 服务器与内嵌网页聊天界面。新增架构定制 HIP/WMMA 内核、NVFP4 与 sub-4-bit STQ 量化包、推测解码与多模态视频输入（FFmpeg CPU 解码）。模型以 .basalt 预打包格式从 Hugging Face 下载，支持 16 GB 显存运行 35B MoE 及混合 GPU+DRAM 运行 122B MoE。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 RDNA 2/3/3.5/4 多架构的原生 ROCm/HIP 后端
- 单二进制零依赖，内嵌网页聊天 UI 与 OpenAI 兼容服务器
- NVFP4 与 sub-4-bit STQ 量化包，16 GB 显存完整运行 35B MoE
- 推测解码与多模态视频输入支持

## 适用场景

- 在 AMD Radeon 显卡上本地运行大语言模型
- 通过 OpenAI 兼容 API 接入本地模型服务
- 低显存（16 GB）设备上运行 MoE 模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: A single-binary, zero-dependency AMD ROCm/HIP inference engine and OpenAI-compatible server for large language model
> L5: Forked from Basalt, with custom HIP/WMMA kernels, RDNA 2/3/3.5/4 multi-architecture support, calibrated NVFP4 and su
> L79: ./build/bin/basalt serve models/Qwen4-35B-A3B-STQ-3.000bpw-16GB.basalt --port 8080

## 星数曲线

```mermaid
xychart-beta
    title "yassinsolim/caldera 星数(近 5 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 5 --> 38
    line [7, 13, 17, 32, 36]
```

2026-12-19 7 → 2026-12-23 36（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9ffe4301f11f` · [字段定义](../../DATASET.md)*
