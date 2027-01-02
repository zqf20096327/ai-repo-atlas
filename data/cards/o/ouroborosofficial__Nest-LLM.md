# ouroborosofficial/Nest-LLM

⭐ 13 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ouroborosofficial/Nest-LLM) · 组织维护

**面向 Blackwell 16 GB GPU 的本地 LLM 推理引擎与配比分支集**

基于上游 Basalt（MIT）的定制分支，目标 NVIDIA Blackwell（sm_120）显卡，围绕 16 GB VRAM GPU 提供本地 LLM 推理引擎与硬件匹配的模型量化包配方（recipe）。单一二进制运行全部配方，含 load-time NVFP-Dual/NVFP4 量化器、EXL3 混合位宽、SMEM 候选缓存、32 GB ZERO-SSD GPU-homed tiering，以及内置 OpenAI/Anthropic 兼容 API 服务的自识别提示。需 CUDA 13.0+、R580+ 驱动，从源码用 CMake/Ninja/uv 构建。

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

- 单一 main 分支二进制运行全部 4 条 recipe 分支
- load-time NVFP-Dual/NVFP4 与 Zipf3-EXL3 混合位宽量化器
- 内置 OpenAI/Anthropic API 服务及 GPU 卸载/加载控制端点
- 按 GPU 型号与系统 RAM 组织的硬件决策流程图

## 适用场景

- 在 RTX 5080 等 16 GB Blackwell GPU 上本地运行 30B–95B 量化模型
- 按自身内存配置选择对应 recipe 分支部署
- 本地起兼容 OpenAI/Anthropic API 的推理服务

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3:  Ouroboros's customized NVIDIA Blackwell (<code>sm_120</code>) local LLM inference engine &amp; hardware-matched 16 
> L33: Every recipe branch shares the exact same unified **Nest-LLM** engine on `main` (requires NVIDIA Blackwell `sm_120`
> L63: ./bin/basalt serve --config recipe/basalt_config.json

## 星数曲线

```mermaid
xychart-beta
    title "ouroborosofficial/Nest-LLM 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-30 11 → 2027-01-02 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2d38daacbf48` · [字段定义](../../DATASET.md)*
